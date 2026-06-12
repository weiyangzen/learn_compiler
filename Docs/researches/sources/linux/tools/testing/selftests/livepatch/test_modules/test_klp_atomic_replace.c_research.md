# Research: sources/linux/tools/testing/selftests/livepatch/test_modules/test_klp_atomic_replace.c

## Purpose
Livepatch module that patches `/proc/meminfo` output and optionally marks itself as an atomic replace patch.

## Important APIs/Data Structures
Uses module parameter `replace`, `livepatch_meminfo_proc_show`, `klp_func` targeting `meminfo_proc_show`, `klp_object` for vmlinux, and `klp_patch.replace`.

## Control Flow
Module init copies the parameter into `patch.replace` and enables the patch. Exit has no custom cleanup.

## Dependencies
Depends on livepatch core, `seq_file`, and the target symbol `meminfo_proc_show`.

## Integration Points
Used by `test-livepatch.sh` and `test-sysfs.sh` to verify multiple patch stacking, replace flag sysfs value, and atomic replacement behavior.

## Risks
Target symbol renaming or proc implementation changes would break the patch. Runtime behavior depends on livepatch replace semantics.

## Test/Build Signals
Successful load produces patched `/proc/meminfo` output and livepatch sysfs state; module metadata includes `MODULE_INFO(livepatch, "Y")`.
