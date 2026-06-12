# Research: sources/linux/tools/testing/selftests/livepatch/test-livepatch.sh

## Purpose
Core livepatch functional test covering vmlinux function patching, multiple patches, atomic replace, and patching functions provided by loadable modules.

## Important APIs/Data Structures
Uses modules `test_klp_livepatch`, `test_klp_syscall`, `test_klp_callbacks_demo`, `test_klp_atomic_replace`, `test_klp_mod_target`, and `test_klp_mod_patch`.

## Control Flow
Scenarios load livepatch modules, verify `/proc/cmdline` or `/proc/meminfo` content, disable/unload patches, count livepatch sysfs entries after atomic replace, and test module-target patching both after and before the target module is loaded.

## Dependencies
Depends on `/proc/cmdline`, `/proc/meminfo`, `/proc/test_klp_mod_target`, livepatch sysfs, and exact dmesg output.

## Integration Points
Coordinates several livepatch test modules and acts as a broad integration test for livepatch stack behavior.

## Risks
Atomic replace and module-coming behavior are sensitive to livepatch core semantics. Exact proc output strings are part of the assertion contract.

## Test/Build Signals
Success is patched proc output appearing only while expected, correct livepatch stack count, and exact dmesg transition logs.
