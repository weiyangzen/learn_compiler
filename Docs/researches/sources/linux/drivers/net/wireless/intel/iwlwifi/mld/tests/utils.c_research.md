# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/tests/utils.c

## Purpose
`tests/utils.c` implements shared KUnit fixtures for MLD tests. It constructs minimal `iwl_mld`, VIF, link, station, channel context, association, EMLSR, RX packet, and information-element objects used by the KUnit suites.

## Important APIs/Data Structures
Public helpers include `iwlmld_kunit_test_init()`, `iwlmld_kunit_add_vif()`, `iwlmld_kunit_add_link()`, `iwlmld_kunit_add_chanctx()`, `iwlmld_kunit_assign_chanctx_to_link()`, `iwlmld_kunit_setup_sta()`, `iwlmld_kunit_setup_mlo_assoc()`, `iwlmld_kunit_setup_non_mlo_assoc()`, `_iwl_mld_kunit_create_pkt()`, `iwlmld_kunit_assoc_emlsr()`, `iwlmld_kunit_gen_element()`, and `iwlmld_kunit_get_phy_of_link()`. It also registers a `iwlmld_valid_test_chandefs` suite to validate test channel definitions.

## Control Flow
The init helper allocates fake trans/device/cfg/fw/hw/wiphy objects, constructs an MLD instance, seeds firmware station/link counts, allocates NVM and scan command state, and marks firmware running. Fixture helpers then allocate and RCU-link mac80211 objects with corresponding MLD-private objects and firmware IDs. Association helpers compose VIF/link/channel/station state; EMLSR setup activates a second link and link-station.

## Dependencies
It depends on KUnit allocation/assertion APIs, Linux device structures, firmware scan/MAC APIs, `iwl-trans.h`, `mld.h`, `iface.h`, `link.h`, `phy.h`, and `sta.h`.

## Integration Points
All listed KUnit suites rely on these helpers for object topology and lock contexts. The helpers intentionally model only enough driver/mac80211 state for unit-level tests, not a full op-mode startup.

## Risks
Fixtures can diverge from real driver initialization; comments already note incomplete HW private allocation, TXQ setup, capabilities, and channel request setup. Tests using these helpers may miss bugs that depend on full mac80211 or firmware state.

## Test/Build Signals
The shared `.init` hook is used by most suites. The built-in chandef suite validates all static channel definitions with `cfg80211_chandef_valid()`, providing a sanity signal for link-selection tests.
