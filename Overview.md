This is an adaptation of the BrainTools UK scripts authored by Dr R. Haartsen to prepare, process, clean and extract Face Event Related Potentials collected with the MATLAB framework TaskEngine (developed by Dr Luke Mason). 
The set of scripts adapted include:
* BraintoolsUKtrt_00_prepdata.m
* BraintoolsUKtrt_01_cleanEEGdata.m
* BraintoolsUKtrt_02_Individual_GrandAverages.m
* BraintoolsUKtrt_03_ERPfeatures.m
And the associated functions: 
* BrtUKtrt_032a_randomNs_indivERPs.m
* BrtUK_01a_Preprocess_Allcond.m
* BrtUK_01ab_preproc_cleandata.m
See the pull history and the _Notes_ for specifics on how and why modifications and alterations were applied. 

The current set of scripts produce:
* Plots: 
  * percentage valid trials when the participants were looking (eye-tracking measured)
  * percentage available EEG trials for participants with valid trials > 60% 
* Datasets:
  * trackers of available and cleaned data
  * grand-averages of event-related potentials by condition (faces upright and checkerboards)
  * event-related potentials features based random sampling of trials by condition (faces upright and checkerboards)
Currently, for comparability, grand-averages and features are calculated for P7 and P8 (where face event-related potentials are stronger). 

_Notes_

The pulls summarise some _bugs_ in the code, defined as "_unexpected_ errors that prevent the scripts' progression". These are due to exceptions in the data that were not encountered or anticipated during the development of these scripts for BrainTools UK. The main unifying reason behind these bugs is that the data does not comply with the '1 row 1 observation, 1 column 1 variable' format (know in data science as _tidy_). This prevents visual inspection and certain instances of automatic progression, needing the implementation of recursive programming throughout and hard coded conditions. As a long term objective, the data ought to be restructured to a tidy format before processing to improve easiness of use and velocity. 