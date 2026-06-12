# Research: sources/linux/tools/testing/selftests/powerpc/mm/large_vm_fork_separation.c

## Purpose
Verifies that large virtual-memory mappings above very high addresses remain separated and consistent across fork.

## Important APIs/Data Structures
Defines fallback `MAP_FIXED_NOREPLACE`, `test()`, and `main()`. Uses high fixed addresses and child-process validation.

## Control Flow
The parent maps memory at large virtual addresses, forks, and checks that parent and child modifications do not unexpectedly alias or corrupt each other after copy-on-write/fork behavior.

## Dependencies
Uses mmap, fork/wait, stdio/stdlib, and `utils.h`.

## Integration Points
Targets PowerPC large address-space handling in the mm selftest set.

## Risks
Address availability depends on kernel/user VA width and ASLR layout. The fallback maps `MAP_FIXED_NOREPLACE` to `MAP_FIXED`, which can be unsafe if the chosen region is not truly free.

## Test/Build Signals
Runtime pass from `large_vm_fork_separation` indicates high-address mappings survived fork with expected separation semantics.
