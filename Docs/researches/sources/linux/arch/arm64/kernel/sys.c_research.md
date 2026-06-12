# Research: sources/linux/arch/arm64/kernel/sys.c

## Purpose
- Provides arm64-native syscall wrappers and the 64-bit syscall dispatch table.
- Handles architecture-specific syscall argument translation where the generic helpers need arm64-specific ABI checks.

## Important APIs/Data Structures
- `SYSCALL_DEFINE6(mmap)` validates page alignment of the raw offset before calling `ksys_mmap_pgoff`.
- `SYSCALL_DEFINE1(arm64_personality)` rejects `PER_LINUX32` when 32-bit EL0 is unsupported.
- `__arm64_sys_ni_syscall` adapts `sys_ni_syscall()` to the `pt_regs` syscall ABI.
- `sys_call_table[]` is populated from `asm/syscall_table_64.h`.

## Control Flow
- Native `mmap` rejects unaligned file offsets, then shifts the offset to page units for the generic helper.
- `arm64_personality` gates 32-bit personality support using runtime CPU capability state.
- The table generation macros first declare per-syscall wrappers, then build the dispatch table with `__arm64_sys_ni_syscall` as the default entry.

## Dependencies
- Depends on generic syscall helpers, `asm/syscall.h`, runtime CPU feature detection, and generated syscall table headers.

## Integration Points
- Consumed by `syscall.c` through `sys_call_table`.
- The `arm64_personality` path links syscall ABI policy to `system_supports_32bit_el0()`.

## Risks
- Syscall table generation is macro-driven; mistakes in wrapper naming or generated headers would fail dispatch broadly.
- `mmap` alignment checks are architecture ABI requirements, so weakening them would create silent userspace ABI drift.

## Test/Build Signals
- The file includes the generated syscall table twice with different macro expansions, which is the expected build pattern for Linux syscall tables.
- `sys_call_table` provides a clear linkage signal for the runtime EL0 SVC path.
