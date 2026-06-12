# Research: sources/linux/tools/testing/selftests/livepatch/test_modules/test_klp_callbacks_demo2.c

## Purpose
Second callback demo livepatch used to test multiple livepatches and atomic replace callback behavior.

## Important APIs/Data Structures
Uses module parameter `replace`, vmlinux-only `klp_object`, no replacement functions, callback logging, and `klp_patch.replace`.

## Control Flow
Init sets `patch.replace` from the module parameter and enables the patch. Callbacks log vmlinux patch/unpatch events.

## Dependencies
Depends on livepatch core and module state strings.

## Integration Points
Used by `test-callbacks.sh` as a second patch stacked with `test_klp_callbacks_demo`.

## Risks
Because it has no real functions, its value is callback and replace sequencing; if livepatch core starts rejecting no-function patches, tests would need adjustment.

## Test/Build Signals
Success is expected callback dmesg and sysfs livepatch lifecycle, with replace behavior controlled by the `replace` parameter.
