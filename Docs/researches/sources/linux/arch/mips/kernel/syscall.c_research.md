# Research: sources/linux/arch/mips/kernel/syscall.c

## Purpose
- Implements MIPS-specific syscall variants whose ABI or semantics differ from generic Linux entry points.
- Includes legacy `pipe`, MIPS-flavored `mmap`, thread-local setup, `sysmips`, and a stub `cachectl`.

## Important APIs/Data Structures
- `sysm_pipe()` returns file descriptors in registers `$v0/$v1` rather than through a userspace pointer.
- `mips_mmap` and `mips_mmap2` validate alignment/granularity before calling `ksys_mmap_pgoff()`.
- `set_thread_area()` updates `thread_info.tp_value` and optional `UserLocal`.
- `mips_atomic_set()` implements the `MIPS_ATOMIC_SET` `sysmips` subcommand with LL/SC or emulated fallback behavior.
- `SYSCALL_DEFINE3(sysmips, ...)` switches on `MIPS_ATOMIC_SET`, `MIPS_FIXADE`, and `FLUSH_CACHE`.

## Control Flow
- Most syscalls are thin wrappers around generic helpers with MIPS ABI validation.
- `mips_atomic_set()` checks alignment/access, performs an atomic userspace store, writes the old value directly into saved return registers, and exits via `syscall_exit`.
- `sysmips()` dispatches feature control paths such as unaligned-access fixup flags and whole-cache flush.

## Dependencies
- Depends on generic file, MM, IPC, and syscall helpers plus MIPS branch, LL/SC, cacheflush, and thread-register infrastructure.
- Shares the `ll_bit`/`ll_task` fallback state with exception-side LL/SC emulation in `traps.c`.

## Integration Points
- Provides syscall bodies referenced by generated MIPS syscall tables.
- `MIPS_FIXADE` directly affects behavior in `unaligned.c` by toggling thread flags.
- `set_thread_area()` interacts with trap/hardware register setup through `UserLocal`.

## Risks
- `mips_atomic_set()` exits through assembly tail control rather than normal C return, so calling convention and saved-register handling are delicate.
- `sysmips` mixes architectural control operations behind one syscall number; unsupported or partially emulated commands can surprise userland.

## Test/Build Signals
- Build signals are the `SYSCALL_DEFINE*` entries and `save_static_function()` usage for special return behavior.
- Runtime validation includes correct `pipe` register returns, alignment checks in `mmap`, working TLS setup, and `MIPS_FIXADE` toggling unaligned emulation policy.
