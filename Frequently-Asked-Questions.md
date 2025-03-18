# WFA Cross-Media Measurement System FAQ

### Q: How is the Halo CMM governed? 
A: Governance is a local market decision. Some of the infrastructure will be open-sourced 
at least as a reference implementation and can be adopted directly if the local market’s 
governing body chooses to do so. 
 
### Q: How do offline data or other data work with the Halo CMM? For example, where 
does linear and OTT fit into this? 
A: ​Other traditional forms of panel-based measurement can be connected to the system 
via the Virtual ID model. This is done by extrapolating the panelist data to a set of virtual 
IDs that match the population size and could include incorporating additional linear TV 
panels into the process. OTT data can be integrated through the Virtual ID models by 
labeling impression logs with Virtual IDs in the same fashion as digital publishers label 
their logs. 
 
### Q: How is R/F deduplicated across platforms? 
A: ​There are two major components that enable reach and frequency deduplication.  

**The first component**, the Virtual People ID, which is built from combined panel assets as the 
source of truth, establishes a common probabilistic identity framework that provides the 
foundation for deduplication across different platforms by labeling each impression with a Virtual 
ID. 

**The second component** refers to the specific methods that deduplicate Reach and 
Frequency from the VID-labeled impression data. After each platform labels its impression data 
according to the VID model, the system transforms the data into private sketches that will be shared 
with the measurement service. These private sketches capture the reach and frequency 
information on each platform and can be combined across platforms by local measurement 
services to produce deduplicated reach and frequency via private cardinality estimators.  
 
### Q: Who owns the intellectual property for Halo CMM, given it’s open-sourced?  
A: Halo CMM has been released under the ​Apache 2.0​ license, and as such, grants anyone “a perpetual, worldwide, non-exclusive, no-charge, royalty-free, irrevocable copyright license.” 
 
### Q: It seems that Halo CMM is built for large publishers. How can you ensure that Halo CMM works for both small publishers and broadcasters, as well as larger media owners?   
A: ​We have spent a considerable amount of time thinking about how to best accommodate 
smaller publishers, including those without logged-in users. We've identified several ways to make 
integration easier with this regard, including:
 
* Creation of a rich set of client libraries in multiple languages that makes it easy to provide input to the measurement system. 
* Creation of a cloud deployment that could be run by the publisher where the only requirement would be that the publisher send logs to this deployment for processing.
* A common deployment of this service that could be run by an independent entity that smaller publishers could integrate with.
* Creation of EDP Aggregator, which importantly reduces costs and other barriers for smaller publishers to participate. 

These provide a range of options that allow a publisher to balance privacy and ease of integration. Of the options we considered, we believe that the Virtual ID model best accommodates publishers without logged-in users, and allows them to have all of their impressions counted while defaulting to the panel demographics for segmentation. 

### Q: How do you ensure the authenticity of the input data to the system?  
A: ​This will be handled by audits and certifications as is common practice, given that this would 
be a potential issue for any cross-publisher measurement system. 

### Q: Who owns, operates, and runs the panel? 
A: ​This should be a local market decision. 
 
### Q: How are panels combined? 
A: ​Methods used to combine data from multiple panels are known as “statistical 
matching” or “data fusion.” An overview can be found in ​Statistical Matching: Theory and 
Practice​. More specifically, ​A Direct Approach to Data Fusion​ describes a method when 
there are common variables between the panels. And, an approach for combining a 
smaller, lower bias panel with a larger, higher bias panel is described in ​Data Enrichment 
for Incremental Reach Estimation​.  
 
### Q: Why does this system calibrate against a panel? 
A: ​Publisher data have known errors that can be corrected by using a panel. For 
example, consumers often own more than one device and sometimes share the same 
device. Device-level data needs to be converted to person-level data to calculate reach and 
frequency. The​ ​panel is treated as a common source of truth for correcting publisher data 
errors and using the same panel data for all publishers will help make the corrections 
consistent across publishers. 
 
### Q: Can you give examples of how different panel sizes will impact the calibration and VID model? 
A:​ Google has been running the VID model in production to measure YouTube for many 
years. Google looked at the error in the VID model as a function of the sample size of its 
panel and found that reach estimates were stable above a sample size of 10,000 people 
and degraded sharply under 5,000 people. However, the sample size required to provide 
sufficient quality would need to be determined separately for the multi-publisher system 
we’re proposing. 
 
### Q: How does panel census calibration work? 
A: ​The panel is used to train a Virtual ID model that maps a publisher's impressions from 
the publisher’s identifier(s), e.g., cookies, user name, etc., to the VID identifier in a 
probabilistic way. This allows publishers to map to VIDs in a consistent way, regardless of 
the persistent identifier they use internally. The panel data is also used to correct errors in 
publisher-provided signals. Demographic information is an example. These are often 
provided to publishers by the users of their services. However, users aren’t always honest 
in providing this information. Panels often have more reliable demographics and can be 
used to correct publisher-provided demographics. More information can be found at ​A 
Method for Measuring Online Audiences​, ​Measuring Cross-Device Online Audiences​, and 
Virtual People: Actionable Reach Modeling​. 
 
### Q: How do individual publishers match with the panel in any given market? 
A:​ We’re proposing a cryptographic protocol that allows publishers and the panel operator 
to exchange information in a secure manner while keeping the identity of the panelist and 
the publisher’s users confidential. Commutative encryption is used, so a “clean room” is 
not required. 
 
### Q: Is the panel described as a single-source panel? 
The panel should reflect the media and devices being targeted by the campaign. Ideally, 
for cross-device, cross-media campaigns, the panel would be a probability-sampled 
“single source” panel that measures digital, linear TV, and OTT across desktop, mobile, 
and TV devices through passive metering technology. 
 
### Q: What are the pros and cons you considered for the census/panel approach outlined? 
A: The pros are: (1) it works for data providers who have different types of user identifiers 
(cookie, device ID, email address, etc), (2) you can measure smaller campaigns and 
campaigns with finer decompositions than measuring within a panel alone, (3) quality 
improves as the publisher identifiers and panel quality improve, (4) it can be applied by 
each data provider within their own systems so their PII doesn’t leave their systems, (5) a 
single publisher version of this approach has been in use in a large-scale production 
environment (YouTube) for many years, and therefore, we believe it could be 
implemented in a reasonable amount of time. The con is that it was designed to work only 
for reach and frequency. We expect a different common identifier will be required for 
outcomes. 
Double Blind Match for Panelist Data 

### Q: Can you explain the double-blind match?  
A: ​On digital, for example, mobile, the match would be done based on Device IDs. Here the 
panel operator would know both the User IDs and Device IDs for their panel participants. These 
IDs would be sent to each platform/publisher for events to be matched against them. The events 
would then be sent back to the panel provider. This process can be carried out under a 
cryptographic protocol such that publishers remain oblivious to the identities of the panelists. 
Additional details about the cryptographic protocol can be provided upon request. 
 
### Q: Do you need a database or clean room for the double-blind match?  
A:​ A clean room is not needed for the double-blind match. Instead, advanced encryption 
techniques can be implemented in a decentralized way. An entity will be required to combine 
these panel assets to build the single source model, but who that entity is and the exact 
approach will be determined at the local level.  

## Virtual ID 
### Q: Who trains the Virtual ID model? 
A: ​The entity that trains and publishes the Virtual ID model for a specific locality will be a 
local implementation decision. Also, note that the architecture can accommodate multiple 
VID models per market, so it is not strictly required that a single entity be solely 
responsible for this. The decision of whether to allow more than one model would also be a 
local decision. 
 
### Q: Can you explain more about VID and methodology?  
A: ​Complete details of the VID model can be found in the paper ​Virtual People: 
Actionable Reach Modeling​. 
 
### Q: How are VIDs created?  
A:​ Virtual IDs are allocated based on the population in the target media market. For 
example, in the US, this would be done with the US census data. This initial allocation 
defines the pool of Virtual IDs across demographic buckets. Then during the execution 
phase publisher, specific IDs are mapped probabilistically to an ID in one of these buckets. 
 
### Q: Is the VID a 1-1 relationship with the actual user? Will all VIDs be mapped to logged-in users? 
A:​ Not exactly. The Virtual ID model maps the user in session to a VID. This mapping is 
established from publisher-provided identifiers along with contextual information about the 
impression. The mapping between impression and VID is consistent to the extent that the 
information provided to the VID model is consistent. That is, the VID model is inherently 
probabilistic but deterministic, given its inputs. Moreover, it is not necessary for users to be 
logged in, which is a strength of this approach compared to other common ID schemes. 
 
### Q: What attributes are held against VID?  
A: ​This is a local market decision and would typically include demographic attributes. 
 
### Q: How does VID operate when a demo is not a major part of a publisher’s offering? 
A: ​If a publisher does not have demographics for its users, for example, if its users are not 
even logged in, the demographics of the panel will be used as an approximation.  
 
### Q: How are VIDs brought together and calibrated? 
A: ​Calibration of the VID model to the panel happens during the construction of the VID 
model itself so that the VIDs produced by the model during the execution phase follow 
this calibration procedure. For additional information, see the question, _H​ow does panel 
census calibration work​, in the Panels section above._ 
 
### Q: Can we get examples of a few VID models? It would be good to see # of features, how they are represented, etc. 
A: ​We will provide an example in the future. 
 
### Q: How often will the model be updated and re-calibrated? A few times a year seems insufficient.  
A: ​The model should be recalibrated whenever the underlying population that the model 
is trying to fit changes. For more stable populations, this could be done several times per 
year, but for less stable populations, a more frequent update may be required. Ultimately, 
this will be decided by the local market. 
 
### Q: From the lens of fraudulent activity, measuring viewability, etc., how do we 
ensure impressions are verified (or meet certain standards like MRC)? 
A: ​At a minimum, this will require publisher audits as common industry practices. We are 
open to discussions about how to ensure the integrity of the system however we also 
believe that any cross-publisher measurement system would face similar challenges. 
 
### Q: How is household-level data reconciled? 
A: ​The Virtual ID model can be trained to produce not just a single VID per input but 
multiple, which also allows it to address co-viewing. 
 
## Documents on VID modeling
Virtual People: Actionable Reach Modeling​ provides an in-depth description of the 
VID model as applied to cross-device reach modeling. 

### Q: Can you provide an overview of the “privacy-focused algorithm on 
measurement”, such as, what are the privacy requirements for the algorithm, what 
are the measurement methodologies used to fulfill the privacy requirements? 
A: ​There are a few requirements for the privacy-focused algorithm on measurement:  

**User re-identification prevention:​** Data providers for this system should be able 
to ensure that their users’ data is not re-identifiable (i.e., an observer seeing any 
data in or output of this system cannot tell if a particular user’s information was 
used in the computation). An exception is where data belongs to consenting 
panelists, whose data is used for calibration of the VID model.  

**User control:​** Data providers should be able to provide their users with 
transparency and control over the collection and use of their data. This refers to 
providing a complete description of what and how data is collected, used, and 
protected.

**Explainability:** ​While user controls and transparency focus on individual user 
data usage, explainability involves decision-making processes about the use of 
algorithms. The privacy-focused algorithm should be clearly explainable to the 
measurement industry and privacy research community. The decision-making 
process of what algorithm will be chosen for measurement and how they will be 
implemented should be transparently documented and open-sourced. 
 
The methodologies being considered are currently all sketch-based. Sketches are 
compact data structures for computing the counts of the number of distinct items in a very 
large data set. Specifically, we are looking at two types of privacy-preserving sketching 
techniques. The first is a locally differential private approach where publishers add noise 
directly to their sketches before sharing them with the measurement service. The other 
approach uses secure multiparty computation (MPC), which is a technique that employs 
advanced encryption methods to ensure that no party learns more than the agreed-upon 
output of the system, which, for the case of reach and frequency estimation, would be the 
estimate itself. A recent whitepaper describing some of the methods under consideration 
can be found ​here​. 
 
### Q: How does panel consent work with multiple data exchanges? 
A: ​Explicit, verifiable user consent from panelists is needed when data providers and 
panel providers want to establish a double-blind match. With data exchanges, only the 
panelists who have granted their consent to all parties involved in the exchanges will 
participate in the double-blind matches and contribute to the panel assets. Panelists 
shouldn’t be surprised to learn that their individual data is shared with or received from 
various data providers.  
 
### Q: In terms of privacy, what methodologies are being used? 
A: ​We are proposing to use a mix of advanced encryption and differential privacy 
technologies to provide strong technical guarantees against the re-identification of users. All 
methods must provide a quantifiable measure of protection for privacy. There are a few 
core privacy-focused methodologies being considered: 
 
**Virtual People IDs:​** Virtual People IDs allow us to establish a common virtual 
identity for every ad impression. Not only do Virtual People IDs provide common 
denominators for reach deduplication, but since they are statistical in nature, there is 
no guarantee that a single person will be assigned the same VID across multiple 
participants. This property may provide some guarantees against user 
re-identification, but we do not have any conclusive results as yet. 

**Private Sketches:** ​Private sketches are space-efficient aggregate data structures 
for representing publisher input data. Private sketches can easily be combined 
with MPC and Differential Privacy to provide strong privacy guarantees for both 
input and output of the cross-media measurement system.  

**Secure Multiparty Computation (MPC):**​ Secure multiparty computation (MPC) 
protocols allow two or more parties to compute a function over their collective 
inputs without revealing to any other parties more about their inputs than the result 
of the computation. In the cross-media measurement design, MPC allows the 
system to measure Reach and Frequency across publishers without revealing to 
any parties more about the input data than the result of the measurement. 

**Differential Privacy:​** Differential Privacy is a mathematical privacy framework that 
provides a quantifiable guarantee that the output of a system does not reveal 
whether the data associated with any single user was used to produce it. 
Differential Privacy requires the incorporation of a small amount of controllable 
noise into the inputs (and/or outputs) of the measurement in order to provide its 
privacy guarantees.  
 
## Documents on Privacy, Sketching, and Secure Multiparty Computation

Why Differential Privacy is awesome​ ​is the first in a series of articles about 
differential privacy. The first article is a primer on differential privacy and why it’s 
important. Subsequent articles are more in-depth.

The Algorithmic Foundations of Differential Privacy​ ​provides an in-depth 
introduction to differential privacy. 

Privacy-Preserving Secure Cardinality and Frequency Estimation​ is a whitepaper 
recently released by Google that describes several Bloom filter-based estimation 
techniques, differentially private extensions of them, and a multiparty compute 
protocol for combining them. 

Mental Poker​ provides a brief introduction to commutative encryption, which is the 
basis for the Double Blind Panel exchange and some of the estimation techniques 
being considered. 

Private Intersection-Sum Protocol with Applications to Attributing Aggregate Ad 
Conversions 

A Pragmatic Introduction to Secure Multi-Party Computation​ is an in-depth 
introduction to MPC. 
Validation 

### Q: How do you plan to validate the proposal and its various parts (e.g. R/F 
estimation)? 
A: ​There will be multiple phases of validation for the different parts of the cross-media 
system.  

**In the first phase,** we will build an evaluation framework for Reach and Frequency 
estimators. The evaluation during this phase will be done on simulated data sets, 
where the estimated reach and frequency will be compared to the simulated reach 
and frequency. This work is being done in collaboration with the MRC.  

**In the second phase,** we will evaluate the proposed reach and frequency 
estimators with real-world cross-media campaign data.  

**In the third phase,** the infrastructure to support the overall measurement system 
will be developed as a proof-of-concept, so we can proceed to an end-to-end 
validation for the system.  
 
**In all phases,** the evaluation framework and source code will be published and 
open-sourced under the Apache 2.0 license. 
 
### Q: How will the R/F estimators be validated? 
A: ​The Reach and Frequency estimators will be validated in two phases. In the first phase 
we will simulate data to represent real-world cross-media campaigns and evaluate each 
candidate estimator against these simulated data. The simulated data are generated from 
several scenarios that were designed to resemble different types of real-world 
cross-media campaigns and stress-tests. In the second phase, we will use real-world 
cross-media campaign data to further ascertain the accuracy of the proposed estimators. 
In addition, most of the candidate reach and frequency estimators have strong theoretical 
results that bound their accuracy and bias.  
 
### Q: Can you provide details on the evaluation framework and examples of the 
sketches (pre and post anonymized)? 
A: ​A forthcoming publication entitled ​Cardinality and Frequency Evaluation Framework 
provides a detailed explanation of the evaluation process. The ​framework itself​ is being 
actively developed on ​GitHub under the Apache 2.0 license. Contributions are welcome