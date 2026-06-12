# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/tests/link-selection.c

## Purpose
`tests/link-selection.c` validates MLD link grading and EMLSR link-pair eligibility logic. It checks grade calculations from channel utilization/load and whether candidate link pairs should allow EMLSR under bandwidth, band, primary-link, low-latency, and channel-load constraints.

## Important APIs/Data Structures
`link_grading_cases[]` describes a link's chandef, active state, signal, QBSS channel-util element, and channel-load value, with expected grade. `link_pair_cases[]` describes two candidate channel definitions, low-latency state, primary-link activity/load, and the expected EMLSR exit reason. Tests call `iwl_mld_get_link_grade()` and `iwl_mld_emlsr_pair_state()`.

## Control Flow
The grading test creates an MLO association fixture, injects BSS/IE/channel-load state into the target link, and compares computed grade. The pair-state test creates two valid MLO links, optionally marks the vif low-latency, simulates primary-link channel load, calls the selection predicate, and checks the returned exit mask/reason.

## Dependencies
It depends on KUnit static stubs, `utils.h`, `mld.h`, `link.h`, `iface.h`, `phy.h`, and `mlo.h`. It uses predefined channel definitions and fixture helpers from `tests/utils.h`/`.c`.

## Integration Points
The suite exercises link-selection logic that is triggered by internal MLO scans, stats-driven channel load updates, and EMLSR transitions. It validates how test phy/channel state maps into selection decisions.

## Risks
The cases cover selected thresholds but not every band-width combination or dynamic scan-update path. The tests simulate channel load directly in `iwl_mld_phy`, so they do not verify stats notification parsing.

## Test/Build Signals
The file registers `iwlmld-link-selection-tests` and `iwlmld_link_pair_allows_emlsr`. Passing suites provide regression coverage for link grade math and EMLSR eligibility reasons.
