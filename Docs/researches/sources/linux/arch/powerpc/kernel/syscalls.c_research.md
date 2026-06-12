# Research: sources/linux/arch/powerpc/kernel/syscalls.c

## Purpose
Holds PowerPC-specific syscall implementations whose ABI semantics differ from generic Linux behavior, mainly mapping, personality handling, split 64-bit arguments, and endian switching.

## Important APIs/data structures
- `do_mmap2()`: shared validator for `mmap` and `mmap2`.
- `SYSCALL_DEFINE6(mmap2)` and `SYSCALL_DEFINE6(mmap)`.
- `do_ppc64_personality()` and `ppc64_personality` syscall wrappers.
- `SYSCALL_DEFINE6(ppc_fadvise64_64)`.
- `SYSCALL_DEFINE0(switch_endian)`.

## Control flow
- `do_mmap2()` validates protection bits with `arch_validate_prot()`, verifies offset alignment for the requested shift, and forwards to `ksys_mmap_pgoff()`.
- `ppc64_personality` preserves `PER_LINUX32` behavior for 32-bit processes running on PPC64 by mapping requests and return values around `ksys_personality()`.
- `ppc_fadvise64_64` merges split 32-bit halves and forwards to `ksys_fadvise64_64()`.
- `switch_endian()` toggles the return MSR little-endian bit and forces `_TIF_RESTOREALL` so userspace GPR state is fully restored after the endian change.

## Dependencies
- Generic syscall backends (`ksys_mmap_pgoff`, `ksys_personality`, `ksys_fadvise64_64`).
- PowerPC pt_regs return-state helpers and thread flags.

## Integration points
- Entries are referenced from the generated syscall tables used by `system_call_exception()`.
- `switch_endian()` affects the architecture return path by changing MSR state rather than just returning a value.

## Risks
- Offset alignment rules differ between `mmap` and `mmap2`; wrong shifts would break user ABI.
- `switch_endian()` depends on the slow return path restoring all required state, not just `r3`.
- Personality preservation for `PER_LINUX32` is subtle and specific to PPC64 compat behavior.

## Test/build signals
- Build signals:
  split between generic and compat/PPC64-only implementations.
- Useful validation:
  `mmap`/`mmap2` offset edge cases, PPC64 personality switching for 32-bit tasks, `ppc_fadvise64_64`, and userspace endian-switch tests.
