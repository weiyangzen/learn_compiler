# Research: sources/linux/arch/arm/mach-tegra/irq.c

## Purpose
- Initializes Tegra interrupt-controller support and the GIC CPU-PM hook needed for suspend/resume.
- The main implementation entry points in this file are `tegra_pending_sgi, tegra_gic_notifier, tegra114_gic_cpu_pm_registration, tegra_init_irq`, which anchor the machine-specific boot or power-management sequence.
- It is keyed to DT compatibles or registration strings such as `arm,cortex-a15-gic, nvidia,tegra20-ictlr, nvidia,tegra30-ictlr`.

## Important APIs/Data Structures
- Key C-visible routines are `tegra_pending_sgi, tegra_gic_notifier, tegra114_gic_cpu_pm_registration, tegra_init_irq`.
- Important structures or typed globals include `notifier_block, of_device_id, device_node`.
- Important constants/macros include `SGI_MASK`.

## Control Flow
- The implementation is organized around `tegra_pending_sgi` and then fans out into `tegra_gic_notifier, tegra114_gic_cpu_pm_registration, tegra_init_irq` as initialization or state transitions continue.
- Device-tree matching or platform registration is anchored by `arm,cortex-a15-gic, nvidia,tegra20-ictlr, nvidia,tegra30-ictlr`, so incorrect compatibles would bypass this path entirely.

## Dependencies
- Direct header dependencies include `linux/cpu_pm.h, linux/interrupt.h, linux/io.h, linux/irqchip/arm-gic.h, linux/irq.h, linux/kernel.h, linux/of_address.h, linux/of.h, and 4 more`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `board.h, iomap.h`.

## Integration Points
- The file integrates with the rest of the platform through DT matching against `arm,cortex-a15-gic, nvidia,tegra20-ictlr, nvidia,tegra30-ictlr`.
- It also shares state or declarations with sibling files through `board.h, iomap.h`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.
- The presence of diagnostics such as `pr_warn("Outdated DT detected, suspend/resume will NOT work\n");` shows that several failure paths are expected to come from missing DT nodes, mapping failures, or invalid runtime state.

## Test/Build Signals
- Runtime signal quality comes from embedded warnings/errors rather than a dedicated self-test harness in this file.
