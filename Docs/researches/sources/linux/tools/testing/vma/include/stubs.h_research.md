# Research: sources/linux/tools/testing/vma/include/stubs.h

## Purpose
Provides broad MM subsystem stubs for kernel VMA code paths that are outside the userspace test model.

## Important APIs/Data Structures
Defines attributes/macros, placeholder structures, and many inline stubs including `userfaultfd_unmap_complete()`, `free_pgd_range()`, `ksm_exit()`, `mmap_action_complete()`, `do_munmap()`, `mmap_assert_locked()`, `can_modify_mm()`, `arch_unmap()`, `is_vm_hugetlb_page()`, `signal_pending()`, and `security_vm_enough_memory_mm()`.

## Control Flow
When included kernel VMA code reaches non-modeled subsystems, these stubs provide simple return values or no-op behavior so the harness can focus on VMA algorithms.

## Dependencies
Depends on local duplicated MM types and shared kernel compatibility macros.

## Integration Points
Makes it possible to compile selected `mm` sources without pulling in the full kernel MM, security, KSM, hugetlb, userfaultfd, and architecture layers.

## Risks
No-op or success-return stubs can hide interactions with non-modeled subsystems; tests are only authoritative for the modeled VMA logic.

## Test/Build Signals
Build success and targeted VMA test results indicate the stub surface remains sufficient.
