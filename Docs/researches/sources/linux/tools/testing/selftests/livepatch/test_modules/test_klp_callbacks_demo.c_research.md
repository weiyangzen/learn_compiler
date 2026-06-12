# Research: sources/linux/tools/testing/selftests/livepatch/test_modules/test_klp_callbacks_demo.c

## Purpose
Livepatch callback demonstration module covering vmlinux, an ordinary target module, and a busy target module.

## Important APIs/Data Structures
Uses module parameter `pre_patch_ret`, callback table fields `pre_patch`, `post_patch`, `pre_unpatch`, `post_unpatch`, target `busymod_work_func`, and `klp_patch`.

## Control Flow
Each callback logs object/module state; pre-patch returns `pre_patch_ret` to allow failure injection. Init enables the patch, which may patch `test_klp_callbacks_busy` with `patched_work_func`.

## Dependencies
Depends on livepatch core and target module names `test_klp_callbacks_mod` and `test_klp_callbacks_busy`.

## Integration Points
Primary module for `test-callbacks.sh`, also used in livepatch stack and sysfs tests.

## Risks
The expected callback strings include exact module-state names. Failure-injection behavior must match livepatch core handling for module coming/going paths.

## Test/Build Signals
Successful scenarios show ordered callback dmesg entries around patching/unpatching transitions and optional failure logs when `pre_patch_ret` is nonzero.
