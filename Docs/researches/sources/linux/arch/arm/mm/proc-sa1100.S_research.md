# Research: sources/linux/arch/arm/mm/proc-sa1100.S

## Purpose
Implements StrongARM-1100/1110 support, extending the SA110-style MMU/cache path with read-buffer management and suspend/resume logic.

## Important APIs/Data Structures
- `cpu_sa1100_*` hooks, including `cpu_sa1100_suspend_size`, `cpu_sa1100_do_suspend`, and `cpu_sa1100_do_resume`.
- `sa1100_crval` and the `sa1100_proc_info` macro for both SA1100 and SA1110 IDs.
- `define_processor_functions sa1100, dabort=v4_early_abort, pabort=legacy_pabort, suspend=1`.

## Control Flow
- Init enables clock switching and allows user-space read-buffer operations.
- `cpu_sa1100_switch_mm()` flushes caches, invalidates the read buffer, loads the new TTBR, and invalidates the TLB.
- Idle uses padded instruction alignment, disables clock switching, forces MCLK through an uncacheable load, waits for interrupt, then restores clock switching.
- Suspend saves domain, PID, and control registers; resume invalidates caches/TLBs and the read buffer, re-enables user read-buffer access, restores state, and resumes via `cpu_resume_mmu`.

## Dependencies
- Shared macros, StrongARM hardware definitions such as `UNCACHEABLE_ADDR`, and v4 writeback helper tables.
- `CONFIG_ARM_CPU_SUSPEND` controls whether the suspend hooks are active in the processor table.

## Integration Points
- The `proc_info` macro emits two CPU matches that share the same runtime behavior.
- Read-buffer control via CP15 `c9` is a StrongARM-specific integration point beyond the generic ARM MM shell.

## Risks
- Read-buffer handling is easy to miss in future changes, yet it directly affects correctness on context switches and resume paths.
- The idle sequence relies on alignment and ordering constraints documented only in comments and instruction layout.

## Test/Build Signals
- Build varies under `CONFIG_ARM_CPU_SUSPEND`.
- Runtime validation includes correct CPU detection, stable context switching, read-buffer correctness, and successful suspend/resume.
