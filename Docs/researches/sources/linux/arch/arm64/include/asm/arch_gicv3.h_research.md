# Research: sources/linux/arch/arm64/include/asm/arch_gicv3.h

## Purpose
This header provides arm64 low-level helpers for accessing the GICv3 CPU interface and redistributor/ITS registers. It also embeds arm64-specific erratum handling and priority-masking policy around those accesses.

## Important APIs/Data Structures
- System-register accessors include `gic_write_dir`, `gic_read_iar_common`, `gic_write_ctlr`, `gic_write_grpen1`, `gic_write_sgi1r`, `gic_read_sre`, `gic_write_sre`, `gic_read_pmr`, `gic_write_pmr`, and `gic_read_rpr`.
- Memory-mapped helpers cover `gic_read_typer`, `gits_write_baser`, `gicr_write_propbaser`, and related ITS/redistributor register accesses.
- Erratum helper `gic_read_iar_cavium_thunderx` implements workarounds for Cavium ThunderX issues.
- Policy helpers include `gic_prio_masking_enabled`, `gic_pmr_mask_irqs`, `gic_arch_enable_irqs`, and `gic_has_relaxed_pmr_sync`.

## Control Flow
- Most helpers are straight-line register reads or writes with the required `isb`, `dsb`, or memory barrier semantics.
- `gic_read_iar` chooses between the common IAR read path and the Cavium erratum path using `alternative_has_cap_unlikely`.
- The Cavium path snapshots active priority state before and after the IAR read and suppresses spurious interrupts by returning `0x3ff` when the active priority list did not change.

## Dependencies
- Includes `asm/sysreg.h`, barrier helpers, cacheflush helpers, and generic GIC common definitions.
- Uses the arm64 alternative framework for erratum selection.

## Integration Points
- Consumed by arm64 interrupt controller code, especially the GICv3 driver.
- Encodes arm64-specific synchronization expectations around architected GIC system registers.
- Exposes cache-maintenance hooks needed for ITS and redistributor table programming.

## Risks
- Interrupt-controller accessors are extremely latency- and correctness-sensitive; missing barriers can produce rare and difficult interrupt ordering bugs.
- Erratum handling is feature-gated, so capability-detection drift could either leave bugs exposed or apply unnecessary slow paths.

## Test/Build Signals
- Build validation comes from inclusion by the GICv3 driver and low-level interrupt code.
- Runtime signals include correct interrupt delivery, SGI sending, and avoidance of ThunderX-specific spurious IAR behavior on affected CPUs.
