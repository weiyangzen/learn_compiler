# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/tests/hcmd.c

## Purpose
`tests/hcmd.c` validates host-command name tables used by the MLD driver. It ensures command arrays are sorted and every registered RX handler command ID has a resolvable non-`UNKNOWN` command string.

## Important APIs/Data Structures
The tests use exported `iwl_mld_groups`, `global_iwl_mld_goups_size`, `iwl_mld_rx_handlers`, and `iwl_mld_rx_handlers_num`. A local `struct iwl_trans` points its `conf.command_groups` at the MLD command group table so `iwl_get_cmd_string()` can resolve names.

## Control Flow
`test_hcmd_names_sorted()` iterates all command arrays and expects monotonically increasing `cmd_id` values. `test_hcmd_names_for_rx()` iterates RX handlers, resolves each command ID to a name, and rejects null or `UNKNOWN` results.

## Dependencies
The file depends on KUnit, `iwl-trans.h`, `mld.h`, command-name exports from the MLD implementation, and the `EXPORTED_FOR_KUNIT_TESTING` namespace.

## Integration Points
The suite protects firmware RX handler registration and debug/trace command-name lookup from drifting apart. It is particularly useful when new handlers are added.

## Risks
The tests only verify lookup table consistency, not handler behavior. A command can have a valid name and still be routed to an incorrect handler. The misspelled exported size symbol name appears intentional in the code and must stay consistent with providers.

## Test/Build Signals
The suite registers as `iwlmld-hcmd-names`. It builds into `iwlmld-tests` and imports the KUnit export namespace. Passing results indicate sorted command arrays and complete names for registered RX handlers.
