# Research: sources/linux/arch/powerpc/kernel/swsusp.c

## Purpose
Provides common PowerPC suspend-to-disk helpers that flush processor state before snapshotting and restore minimal CPU/MMU state after resume.

## Important APIs/data structures
- `save_processor_state()`: flushes special register state from CPU into `current->thread` and disables hard IRQs on PPC64.
- `restore_processor_state()`: re-establishes the MMU context on PPC32.

## Control flow
- Before snapshot creation, `save_processor_state()` calls `flush_all_to_thread(current)` so low-level hibernation assembly does not need to save lazy CPU state separately.
- On PPC64 it additionally hard-disables interrupts before the architecture-specific save path.
- After resume, PPC32 calls `switch_mmu_context()` to restore the active MM context expected by the resumed kernel image.

## Dependencies
- Thread state flushing through `flush_all_to_thread()`.
- PPC32 MMU context switching via `switch_mmu_context()`.
- Current task state from `asm/current.h`.

## Integration points
- Used by generic software suspend/hibernate flow before entering `swsusp_arch_suspend` assembly and after returning from architecture resume.

## Risks
- Intentionally minimal, so it relies on assembly restore paths and per-arch resume code to rebuild the rest of the machine state.
- PPC32 and PPC64 behavior diverge; wrong assumptions about common behavior could leave MMU or IRQ state mismatched.

## Test/build signals
- Build signals:
  very small file, compile-time split between `CONFIG_PPC32` and `CONFIG_PPC64`.
- Useful validation:
  hibernate/resume on both 32-bit and 64-bit kernels, especially around lazy FP/vector state persistence and MMU correctness after resume.
