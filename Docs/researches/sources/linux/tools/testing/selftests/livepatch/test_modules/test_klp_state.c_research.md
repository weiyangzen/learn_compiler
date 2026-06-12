# Research: sources/linux/tools/testing/selftests/livepatch/test_modules/test_klp_state.c

## Purpose
Livepatch module testing system state storage without migration support.

## Important APIs/Data Structures
Uses `klp_state` with `CONSOLE_LOGLEVEL_STATE_VERSION 1`, callbacks that allocate/store/restore/free `console_loglevel`, and `klp_patch.replace = true`.

## Control Flow
Pre-patch allocates state memory. Post-patch stores current `console_loglevel` and sets it to `CONSOLE_LOGLEVEL_MOTORMOUTH`. Pre-unpatch restores it. Post-unpatch frees state memory. Init enables the patch.

## Dependencies
Depends on livepatch state APIs, printk globals, and slab allocation.

## Integration Points
Used by `test-state.sh` to validate base state modification and incompatibility with newer cumulative state.

## Risks
Failure in cleanup callbacks could leave global console loglevel changed or leak state memory. Version 1 intentionally cannot migrate.

## Test/Build Signals
Expected dmesg shows allocation, fixing, restoring, and freeing around livepatch transitions.
