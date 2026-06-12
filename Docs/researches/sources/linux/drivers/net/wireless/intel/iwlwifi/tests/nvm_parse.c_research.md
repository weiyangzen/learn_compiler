# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/tests/nvm_parse.c

## Purpose
This KUnit file validates how iwlwifi NVM channel flags translate into regulatory rule flags for 6 GHz VLP client/AP behavior.

## Important APIs/data structures
The file imports `EXPORTED_FOR_KUNIT_TESTING`, includes `<iwl-nvm-parse.h>`, and defines parameter cases in `struct nvm_flag_case`. It exercises `iwl_nvm_get_regdom_bw_flags()` and checks flags such as `NVM_CHANNEL_VLP`, `NVM_CHANNEL_VLP_AP_NOT_ALLOWED`, `NL80211_RRF_NO_6GHZ_VLP_CLIENT`, and `NL80211_RRF_ALLOW_6GHZ_VLP_AP`.

## Control flow
`test_nvm_flags()` receives a parameterized case, calls `iwl_nvm_get_regdom_bw_flags()` with the case's NVM flags and an empty regulatory capability structure, then fails if required bits are absent or forbidden bits are present. `KUNIT_ARRAY_PARAM_DESC()` generates readable parameters from the case descriptions.

## Dependencies
The test depends on KUnit parameterization, cfg80211 regulatory flag definitions, and iwlwifi NVM parse internals exported for tests.

## Integration points
This suite is compiled into `iwlwifi-tests.o` by the tests Makefile and protects regulatory behavior used by channel creation and domain parsing paths.

## Risks
Regulatory semantics are policy-sensitive. A change in cfg80211 flag meaning or NVM flag interpretation can require updating both implementation and expected cases. The current cases focus on VLP bits and do not cover all regulatory flag combinations.

## Test/build signals
The KUnit suite name is `iwlwifi-nvm_flags`. Passing signals mean the tested VLP AP/client combinations produce expected set and clear regulatory rule bits.
