# Research: sources/linux/tools/testing/selftests/livepatch/test-callbacks.sh

## Purpose
Validates livepatch object callback ordering for vmlinux and module objects across load, unload, module-coming, module-going, pre-patch failure, busy transitions, multiple livepatches, and atomic replace.

## Important APIs/Data Structures
Uses harness functions from `functions.sh` and modules `test_klp_callbacks_demo`, `test_klp_callbacks_demo2`, `test_klp_callbacks_mod`, and `test_klp_callbacks_busy`.

## Control Flow
The script runs sequential scenarios, each starting with `start_test`, manipulating module/livepatch load order, and verifying exact dmesg with `check_result`. It also changes `pre_patch_ret` and uses `load_lp_nowait` to observe a blocked transition.

## Dependencies
Depends on livepatch callback modules, module loader behavior, sysfs transition files, and exact kernel log filtering from the harness.

## Integration Points
Pairs with the callback demo modules in `test_modules` and exercises livepatch core module notifier paths.

## Risks
Highly sensitive to callback log ordering and module state strings. Busy-transition tests rely on a worker remaining in a patched function until cleanup.

## Test/Build Signals
Success is every scenario's dmesg matching expected pre/post patch and unpatch callback sequences.
