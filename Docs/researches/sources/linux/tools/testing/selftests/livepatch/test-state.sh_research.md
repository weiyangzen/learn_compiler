# Research: sources/linux/tools/testing/selftests/livepatch/test-state.sh

## Purpose
Tests livepatch system state allocation, migration, takeover, compatibility, and incompatible cumulative patch rejection.

## Important APIs/Data Structures
Uses modules `test_klp_state`, `test_klp_state2`, and `test_klp_state3`, plus livepatch load/disable/unload helpers.

## Control Flow
Four scenarios verify single patch state allocation/restoration, takeover by a cumulative replacement patch, compatible cumulative patches sharing state across unload/reload, and rejection of an incompatible older state version.

## Dependencies
Depends on livepatch state callback modules and dmesg messages emitted by their state-management callbacks.

## Integration Points
Pairs with the state modules that manipulate `console_loglevel` through `klp_state`.

## Risks
Exact state compatibility rules and messages are kernel-contract sensitive. Failures could leave console loglevel changed if cleanup callbacks fail.

## Test/Build Signals
Success is exact expected dmesg for allocation, takeover, restoration, free, and invalid-parameters rejection.
