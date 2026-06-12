# Research: sources/linux/arch/loongarch/include/asm/paravirt.h

## Purpose
Defines the LoongArch-side contract for paravirtual init hooks.

## Important APIs/Data Structures
- functions/hooks: pv_ipi_init, pv_time_init, pv_spinlock_init

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as pv_ipi_init, pv_time_init, pv_spinlock_init. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- configuration toggles referenced directly: CONFIG_PARAVIRT

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
Build coverage depends on configuration such as CONFIG_PARAVIRT. The practical signal is that LoongArch kernels compile cleanly with those options on and the related runtime path executes without architecture-specific warnings.
