# Research: sources/linux/arch/sparc/kernel/sys_sparc_32.c

## Purpose
This file implements nonstandard 32-bit SPARC syscalls and architecture-specific mmap policy. It covers page-size reporting, SPARC pipe semantics, mmap/mmap2 address validation, a legacy unimplemented-syscall trap, breakpoint signaling, signal-action wrappers, and domain-name copying.

## Important APIs/data structures
- Syscalls: `sys_getpagesize`, `sys_sparc_pipe`, `sys_mmap2`, `sys_mmap`, `sys_sparc_remap_file_pages`, `sys_nis_syscall`, `sys_sparc_sigaction`, `sys_rt_sigaction`, `sys_getdomainname`.
- Address-space helpers: `arch_get_unmapped_area()`, `sparc_mmap_check()`.
- Trap helper: `sparc_breakpoint(struct pt_regs *regs)`.
- Key constants/structures: `TASK_SIZE`, `TASK_UNMAPPED_BASE`, `SHMLBA`, `struct vm_unmapped_area_info`.

## Control flow
- `arch_get_unmapped_area()` enforces cache-aliasing constraints for shared mappings, rejects overlarge regions, computes alignment for shared or hugepage-backed mappings, and delegates free-range search to `vm_unmapped_area()`.
- `sys_sparc_pipe()` uses `do_pipe_flags()` and returns the second fd via register `UREG_I1`, preserving the SPARC ABI.
- `sys_mmap2()` and `sys_mmap()` translate offsets into the units expected by `ksys_mmap_pgoff()`.
- `sys_nis_syscall()` logs a few invocations of unimplemented SPARC syscalls and then returns `-ENOSYS`.
- `sparc_breakpoint()` always delivers `SIGTRAP` at the current PC.
- Signal-action wrappers preserve the SPARC convention of negated signal numbers before calling the generic signal handlers.
- `sys_getdomainname()` reads `utsname()->domainname` under `uts_sem`, validates the user buffer length, and copies the string to userspace.

## Dependencies
- Generic MM/VFS/signal infrastructure.
- SPARC ABI register layout through `current_pt_regs()` and `struct pt_regs`.
- Hugepage alignment helpers and common mmap code.

## Integration points
- Function prototypes live in `systbls.h` and the generated syscall tables.
- `arch_get_unmapped_area()` plugs into generic mmap handling for the architecture.
- `sparc_breakpoint()` is a trap entry target from low-level exception code.

## Risks
- Address-validation and cache-coloring rules are architecture-specific; mistakes cause hard-to-debug aliasing or invalid mapping behavior.
- The legacy `nis_syscall` limiter uses a static counter without synchronization, which is acceptable for logging throttling but imprecise.
- Signal syscall wrappers depend on the SPARC-specific negative-signal calling convention remaining consistent with entry code.

## Test/build signals
- Build signals include standard syscall macro expansion and architecture mmap hook linkage.
- Runtime validation includes correct `pipe()`, `mmap()`, `SIGTRAP`, and `getdomainname()` behavior for 32-bit SPARC binaries.
- Unimplemented-syscall printk output is a visible signal when legacy binaries hit absent SPARC-only syscalls.
