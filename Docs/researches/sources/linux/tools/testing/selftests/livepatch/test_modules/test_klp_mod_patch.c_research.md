# Research: sources/linux/tools/testing/selftests/livepatch/test_modules/test_klp_mod_patch.c

## Purpose
Livepatch module that patches a function provided by the separate `test_klp_mod_target` module.

## Important APIs/Data Structures
Uses replacement `livepatch_mod_target_show`, `klp_func.old_name = "test_klp_mod_target_show"`, `klp_object.name = "test_klp_mod_target"`, and `klp_patch`.

## Control Flow
Init enables a patch for the named target module. The patch can be loaded before or after the target module; livepatch core applies it when the target is present.

## Dependencies
Depends on livepatch core, `seq_file`, and the target module exporting a patchable symbol with matching name.

## Integration Points
Used by `test-livepatch.sh` module-function patching scenarios.

## Risks
The target function must remain noinline/patchable and retain its symbol name. Load order changes are intentionally part of coverage.

## Test/Build Signals
Success is `/proc/test_klp_mod_target` returning the patched string while the livepatch is enabled.
