# Research: sources/llvm-project/libc/include/sys/syscall.h.def

## Purpose
`sources/llvm-project/libc/include/sys/syscall.h.def` is a libc header definition fragment used by the include generation/install path. It records preprocessor declarations that complement the YAML metadata for the matching public header.

## Important APIs/Data Structures
Important local preprocessor APIs are `LLVM_LIBC_SYS_SYSCALL_H`, `SYS_FAST_atomic_update`, `SYS_FAST_cmpxchg`, `SYS_FAST_cmpxchg64`, `SYS__llseek`, `SYS__newselect`, `SYS__sysctl`, `SYS_accept`, `SYS_accept4`, `SYS_access`, `SYS_acct`, `SYS_acl_get`, `SYS_acl_set`, `SYS_add_key`, `SYS_adjtimex`, `SYS_afs_syscall`, `SYS_alarm`, `SYS_alloc_hugepages`, `SYS_arch_prctl`, `SYS_arm_fadvise64_64`, and 568 more. Includes are `asm/unistd.h`, and guards are `LLVM_LIBC_SYS_SYSCALL_H`, `SYS_FAST_atomic_update`, `SYS_FAST_cmpxchg`, `SYS_FAST_cmpxchg64`, and 584 more.

## Control Flow
Control flow is preprocessing only: guards and conditional directives select which macro definitions are visible to the generated public header.

## Dependencies
Dependencies include `asm/unistd.h` plus the public-header generator that places this fragment beside YAML-declared symbols.

## Integration Points
This fragment integrates with the matching YAML header spec and generated include tree, supplying macro-level details that are awkward or target-sensitive in YAML alone.

## Risks
Risks include macro value drift from platform ABI expectations and conditional definitions differing from the generated header's feature-test behavior.

## Test/Build Signals
Build signals are successful preprocessing of the generated header. Test signals are compile-time checks for expected macro names and values on supported targets.
