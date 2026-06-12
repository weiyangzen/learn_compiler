# Research: sources/linux/tools/testing/selftests/livepatch/test_modules/test_klp_mod_target.c

## Purpose
Target module that exposes a proc file backed by a patchable show function.

## Important APIs/Data Structures
Uses `proc_create_single`, `proc_remove`, `seq_file`, global `pde`, and `noinline int test_klp_mod_target_show`.

## Control Flow
Init logs, creates `/proc/test_klp_mod_target`, and returns `-ENOMEM` on failure. The show function emits original output. Exit logs and removes the proc entry.

## Dependencies
Depends on procfs and kernel module infrastructure.

## Integration Points
Patched by `test_klp_mod_patch.c` and driven by `test-livepatch.sh`.

## Risks
The livepatch depends on the exact symbol name and function remaining patchable. Proc entry creation failure aborts module load.

## Test/Build Signals
Before patching, reading `/proc/test_klp_mod_target` returns `test_klp_mod_target: original output`; after patching it returns the patch module message.
