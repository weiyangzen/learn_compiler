# Research: sources/linux/tools/testing/selftests/kvm/lib/arm64/gic_v3.c

## Purpose
This file implements guest-side GICv3 programming for ARM64 KVM selftests. It initializes the distributor, redistributors, and CPU interface, and provides helpers for manipulating interrupt priority, enablement, active/pending state, grouping, and LPIs.

## Important APIs/data structures
`struct gicv3_data` records `nr_cpus` and `nr_spis`. `enum gicv3_intid_range` classifies SGIs, PPIs, and SPIs. Internal helpers include RWP waiters, redistributor base calculation, register field accessors, and generic interrupt-register access via `gicv3_access_reg()`. Exported integration is `const struct gic_common_ops gicv3_ops`, plus direct helpers `gicv3_reg_readl()`, `gicv3_reg_writel()`, `gicv3_getl_fields()`, `gicv3_setl_fields()`, and `gic_rdist_enable_lpis()`.

## Control flow
`gicv3_init()` validates CPU count, discovers the SPI count from `GICD_TYPER`, clamps it, and initializes the distributor. `gicv3_dist_init()` disables the distributor, marks SPIs as non-secure Group 1, clears active/enabled state, sets default priorities, then enables ARE and Group 1 delivery. Each vCPU runs `gicv3_cpu_init()`, which validates `GICR_TYPER`, wakes the redistributor, initializes SGI/PPI state, enables ICC system register access, sets priority mask, and enables non-secure Group 1 interrupts. Runtime interrupt operations use register offsets and field widths to read/write the appropriate distributor or redistributor bank.

## Dependencies
The implementation depends on ARM64 system register accessors, GICv3 register definitions, `readl/writel/readq/writeq`, `udelay()`, barriers, and guest assertions. It assumes the VGIC MMIO regions are mapped at the GVA/GPA constants from the GIC headers.

## Integration points
`gic.c` selects `gicv3_ops` as the concrete backend. `vgic.c` maps the distributor and redistributor regions so this guest code can access them. ITS/LPI tests use `gic_rdist_enable_lpis()`.

## Risks
The code assumes sequential redistributor layout and that `GICR_TYPER.Processor_number` equals the vCPU ID. RWP wait loops rely on bounded polling and will guest-assert if KVM emulation fails to settle. Register helpers only support 32-bit field registers.

## Test/build signals
Build requires ARM64 GICv3 definitions and system register macros. Runtime failures surface as guest assertions during initialization or bounded RWP waits, while interrupt tests validate acknowledge/EOI and active/pending behavior.
