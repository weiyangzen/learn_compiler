# Research: sources/linux/tools/testing/selftests/livepatch/test-shadow-vars.sh

## Purpose
Runs the livepatch shadow variable API module test and verifies its logged sequence.

## Important APIs/Data Structures
Uses `test_klp_shadow_vars` and harness functions `load_mod`, `unload_mod`, and `check_result`.

## Control Flow
The script sets up the livepatch environment, loads the shadow-variable test module, unloads it, and compares dmesg output showing get, allocate, get-or-allocate, free, and free-all behavior.

## Dependencies
Depends on the `test_klp_shadow_vars` module and exact pointer-normalized dmesg strings emitted by that module.

## Integration Points
Pairs directly with `test_modules/test_klp_shadow_vars.c` to validate the kernel livepatch shadow variable API.

## Risks
Expected output is long and order-sensitive. Pointer normalization in the module must stay stable for the shell comparison.

## Test/Build Signals
Success is exact `check_result` match for the full shadow-variable lifecycle and module unload.
