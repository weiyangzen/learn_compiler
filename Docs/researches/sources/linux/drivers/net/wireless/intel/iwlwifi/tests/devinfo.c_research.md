# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/tests/devinfo.c

## Purpose
This file implements KUnit validation for iwlwifi PCI device-info tables and related RF/MAC configuration metadata. It checks table ordering, matching behavior, duplicate configs/names, subdevice mask rules, PCI ID coverage, and firmware API range consistency.

## Important APIs/data structures
The suite imports `EXPORTED_FOR_KUNIT_TESTING` and uses `iwl_dev_info_table`, `iwl_dev_info_table_size`, `iwl_hw_card_ids`, `struct iwl_dev_info`, `struct iwl_rf_cfg`, `struct iwl_mac_cfg`, and `iwl_pci_find_dev_info()`. Test helpers include `iwl_pci_print_dev_info()` for debug diagnostics.

## Control flow
`devinfo_table_order()` iterates each device-info entry and verifies that a lookup using its match fields returns the same table entry, catching shadowed or misordered entries. Other tests compare discrete/integrated match variants, enforce non-null names, reject duplicate config contents and duplicate names, validate subdevice mask usage, require Killer entries to use concrete subdevices, confirm PCI IDs match with `pci_match_id()`, reject duplicate MAC config contents, enforce paired min/max firmware API fields, and ensure concrete PCI IDs have matching device-info entries where applicable.

## Dependencies
The file depends on KUnit, Linux PCI ID matching, and iwlwifi driver tables exported for testing. Conditional logic accounts for `CONFIG_IWLMVM` or `CONFIG_IWLMLD` when skipping selected Bz platform PCI ID checks.

## Integration points
The tests are compiled into the `iwlwifi-tests` module by the tests Makefile. They protect driver probe matching, user-visible device naming, firmware API selection, and RF/MAC config table maintenance.

## Risks
The tests compare full structure contents with `memcmp()`, so intentional padding or semantically equivalent but byte-different configs require care. Matching-order checks can fail when a broad wildcard entry is added before a more specific one. Conditional skips must stay aligned with supported platform table semantics.

## Test/build signals
The KUnit suite name is `iwlwifi-devinfo`. Passing signals mean every listed devinfo entry is reachable, names/configs are not accidentally duplicated, PCI ID table entries remain internally consistent, and firmware API min/max fields are paired.
