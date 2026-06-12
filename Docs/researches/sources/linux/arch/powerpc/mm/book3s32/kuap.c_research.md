# Research: sources/linux/arch/powerpc/mm/book3s32/kuap.c

## Purpose
Initializes Kernel Userspace Access Protection state for Book3S32 by setting the segment-register KS bit when KUAP is enabled and downgrading CPU feature flags when disabled.

## Important APIs/Data Structures
The only API is `setup_kuap(bool disabled)`. Important data are `init_mm.context.sr0`, `current->thread.sr0`, `cur_cpu_spec->mmu_features`, and the `SR_KS` segment bit.

## Control Flow
If KUAP is enabled, the function updates the active and initial segment state to set `SR_KS` and issues `isync` after `mtsr`-style effects. On the boot CPU only, it then either clears the MMU feature bit when disabled or logs activation when enabled.

## Dependencies
Depends on `asm/kup.h`, SMP helpers, segment-register accessors, and CPU specification tables.

## Integration Points
This is the setup-side counterpart to runtime KUAP checks in low-level MMU code such as `hash_low.S`.

## Risks
Because it mutates both live segment state and advertised CPU feature bits, partial initialization would create inconsistent protection behavior across CPUs. The boot-CPU-only feature mutation is especially easy to overlook.

## Test/Build Signals
Built only when `CONFIG_PPC_KUAP` selects it in the local Makefile. No self-test is present in the listed subset.
