# Research: sources/linux/arch/arm64/include/asm/mman.h

## Purpose
Implements the arm64 architecture policy hooks that translate userspace `mmap` protections and flags into VM flags, covering BTI, MTE, protection keys, and guarded control-stack constraints.

## Important APIs/Data Structures
Important hooks are `arch_calc_vm_prot_bits()`, `arch_calc_vm_flag_bits()`, `arch_validate_prot()`, and `arch_validate_flags()`.

## Control Flow
Given a requested `prot`, `pkey`, file, and mapping flags, the helpers accumulate architecture-specific VM bits only when the CPU supports the relevant feature. BTI and MTE permissions are turned into VM flags, MTE allowance is restricted mostly to anonymous or RAM-backed mappings, unsupported `prot` bits are rejected, and shadow-stack mappings are checked to ensure they are non-executable and not shared.

## Dependencies
Depends on uapi `mman` constants, shmem/hugetlb helpers, optional pkeys support, and runtime feature detection for BTI, MTE, GCS, and POE.

## Integration Points
Used by the generic memory-management core during mmap/mprotect validation and VMA flag computation on arm64.

## Risks
These hooks are part of the user ABI. Incorrect validation can expose unsupported execution/tagging modes, reject valid mappings, or weaken protections like GCS or MTE eligibility.

## Test/Build Signals
Signals are successful mmap/mprotect selftests for BTI, MTE, pkeys, and shadow stacks, plus consistent VMA flag behavior visible through procfs or ptrace tooling.
