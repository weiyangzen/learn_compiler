# Research: sources/linux/include/linux/ieee80211-he.h

## Purpose
This header defines IEEE 802.11ax HE wire-format elements, capability bit masks, and inline validation/size helpers. It covers TWT setup, HE capabilities, HE operation, spatial reuse, MU EDCA, 6 GHz operation, transmit power envelope, and 6 GHz capability fields.

## Important APIs/Data Structures
Core structures include `struct ieee80211_twt_params`, `struct ieee80211_twt_setup`, `struct ieee80211_he_cap_elem`, `struct ieee80211_he_mcs_nss_supp`, `struct ieee80211_he_operation`, `struct ieee80211_he_spr`, `struct ieee80211_mu_edca_param_set`, `struct ieee80211_he_6ghz_oper`, `struct ieee80211_tx_pwr_env`, and `struct ieee80211_he_6ghz_capa`. Helpers include `ieee80211_he_mcs_nss_size()`, `ieee80211_he_ppe_size()`, `ieee80211_he_capa_size_ok()`, `ieee80211_valid_tpe_element()`, `ieee80211_he_oper_size()`, `ieee80211_he_6ghz_oper()`, and `ieee80211_he_spr_size()`.

## Control Flow
HE capability parsing begins with the fixed capability element, computes MCS/NSS field length from PHY channel-width bits, optionally computes PPE threshold length, and then validates the final length. HE operation parsing computes optional trailing fields from operation parameter bits before extracting 6 GHz operation data. TPE validation decodes count, interpretation, and category fields, then checks the expected number of power entries and optional extension data.

## Dependencies
The header includes `linux/types.h` and `linux/if_ether.h`. It relies on bit helpers, endian helpers, `hweight8()`, `DIV_ROUND_UP()`, and UAPI/kernel 802.11 constants from surrounding include context.

## Integration Points
Wireless management-frame parsing, association negotiation, 6 GHz regulatory handling, TWT support, power-limit interpretation, and rate capability selection consume these definitions. EHT support includes this header because EHT size calculations depend on HE capability channel-width bits.

## Risks
All variable-length helpers require callers to provide a valid base pointer and length; direct access to optional arrays is unsafe without prior size validation. Several fields are split across bytes, so masks and shifts must be used carefully. Regulatory and transmit-power envelope interpretation is security- and compliance-sensitive. HE/VHT/HT maximum A-MPDU factors interact, so code must avoid reading one capability generation in isolation.

## Test/Build Signals
Build signals are wireless stack and driver configurations using HE. Runtime tests should cover HE capability elements with and without 160/80+80 support, PPE presence, HE operation optional field combinations, TPE EIRP/PSD forms including extension fields, spatial reuse size calculation, and 6 GHz operation extraction.
