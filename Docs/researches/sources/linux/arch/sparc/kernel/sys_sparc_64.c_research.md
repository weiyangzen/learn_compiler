# Research: sources/linux/arch/sparc/kernel/sys_sparc_64.c

## Purpose
This file implements SPARC64-specific syscalls and memory-layout policy, including 32-bit-on-64-bit layout decisions, SysV IPC multiplexing, SPARC personality quirks, breakpoint handling, old timeval adaptation for adjtimex APIs, utrap installation, memory-ordering control, and architecture-specific `mmap` address validation.

## Important APIs/data structures
- Mapping/layout helpers: `invalid_64bit_range()`, `arch_get_unmapped_area()`, `arch_get_unmapped_area_topdown()`, `get_fb_unmapped_area()`, `arch_pick_mmap_layout()`, `sparc_mmap_check()`.
- Syscalls: `sys_getpagesize`, `sys_sparc_pipe`, `sys_sparc_ipc`, `sys_sparc64_personality`, `sys_mmap`, `sys64_munmap`, `sys64_mremap`, `sys_nis_syscall`, `sys_getdomainname`, `sys_sparc_adjtimex`, `sys_sparc_clock_adjtime`, `sys_utrap_install`, `sys_memory_ordering`, `sys_rt_sigaction`, `sys_kern_features`.
- Trap helper: `sparc_breakpoint(struct pt_regs *regs)`.
- State touched: thread flags (`TIF_32BIT`), `mm->mmap_base`, `MMF_TOPDOWN`, `current_thread_info()->utraps`.

## Control flow
- Address-space helpers distinguish 32-bit and 64-bit tasks, avoid the SPARC64 VA exclusion hole, optionally color-align shared/file-backed mappings, and fall back between topdown and bottom-up search strategies.
- `get_fb_unmapped_area()` tries progressively smaller alignment goals to give framebuffer mappings large-alignment placement.
- `arch_pick_mmap_layout()` selects legacy bottom-up or randomized topdown layout based on task mode, personality flags, stack rlimit, and `sysctl_legacy_va_layout`.
- `sys_sparc_ipc()` demultiplexes old SysV IPC operations into the corresponding `ksys_*` helpers, with special handling for `SHMAT` result storage.
- `sparc_breakpoint()` enters exception context, truncates PCs for 32-bit tasks, and delivers `SIGTRAP`.
- `sys_sparc_adjtimex` and `sys_sparc_clock_adjtime` adapt the `__kernel_timex` timeval field because SPARC64 retains a 32-bit `tv_usec` ABI.
- `sys_utrap_install()` validates the trap type, lazily allocates or duplicates the per-thread utrap table, and updates handler pointers while supporting “query only” requests.
- `sys_memory_ordering()` writes the thread’s memory-ordering model into `regs->tstate`.

## Dependencies
- Generic MM, SysV IPC, personality, timing, and signal subsystems.
- SPARC64 ABI definitions including `VA_EXCLUDE_*`, `TSTATE_MM`, and user trap (`utrap`) types.
- Exception-context helpers and thread-info allocation helpers.

## Integration points
- Declared in `systbls.h` and referenced by generated syscall tables and assembly syscall entry code.
- The mmap hooks affect every userspace mapping decision on SPARC64.
- `utrap_install` integrates with SPARC user trap support elsewhere in the architecture.
- `kern_features` exposes architecture capabilities to userspace.

## Risks
- Address-space policy is subtle and split across 32-bit and 64-bit processes; regressions can break mapping placement or collide with the VA hole.
- `sys_sparc_ipc()` is a legacy multiplexor that must preserve obscure ABI details.
- Utrap table sharing/copy-on-write logic is manual and can leak or miscount references if surrounding ownership changes.
- `memory_ordering` directly mutates trap-state bits, so validation is intentionally strict.

## Test/build signals
- Runtime validation should include 32-bit and 64-bit mmap placement, SysV IPC behavior, `adjtimex`, user traps, and personality transitions.
- Build signals include successful expansion of SPARC-specific syscall names like `SYSCALL_DEFINE2(64_munmap, ...)`.
- `EXPORT_SYMBOL(get_fb_unmapped_area)` indicates external in-kernel users rely on the mapping helper ABI.
