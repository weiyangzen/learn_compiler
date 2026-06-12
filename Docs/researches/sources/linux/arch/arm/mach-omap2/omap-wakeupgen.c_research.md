# Research: sources/linux/arch/arm/mach-omap2/omap-wakeupgen.c

## Purpose
Implements the OMAP WakeupGen irqchip layer that sits in front of the ARM GIC for wake-capable external interrupts, including mask/unmask handling, affinity bookkeeping, SAR save/restore, CPU hotplug handling, and DT-based irq-domain creation.

## Important APIs/Data Structures
- Global state: `wakeupgen_base`, `sar_base`, `irq_target_cpu[]`, `irq_banks`, `max_irqs`, `omap_secure_apis`.
- `struct omap_wakeupgen_ops` abstracts context save/restore per SoC family.
- Exported helpers:
- `void __iomem *omap_get_wakeupgen_base(void)`
- `int omap_secure_apis_support(void)`
- Core irqchip callbacks: `wakeupgen_mask`, `wakeupgen_unmask`, `wakeupgen_irq_set_type`.
- DT init entry: `wakeupgen_init(...)` registered via `IRQCHIP_DECLARE`.

## Control Flow
During irqchip init, `wakeupgen_init()` validates the parent GIC domain, maps the wakeupgen registers, selects per-SoC bank counts and save/restore ops, creates a hierarchical irq domain, clears all wake masks, initializes all IRQ targets to the boot CPU, optionally enables OMAP5/DRA7 ES2 PM mode through a secure monitor call, then registers hotplug and CPU-PM notifiers and caches SAR base. Runtime masking and unmasking wrap parent GIC operations with wakeupgen bit updates under a raw spinlock. CPU hotplug callbacks snapshot or restore whole-bank masks per CPU. CPU-PM entry/exit either saves context into SAR RAM directly or delegates to secure firmware, depending on device type and SoC.

## Dependencies
- Generic Linux IRQ hierarchy, DT address parsing, CPU hotplug, CPU-PM notifiers, and spinlocks.
- OMAP secure dispatcher and SAR layout constants.
- SoC detection from `soc.h` and PM errata helpers from `pm.h`.

## Integration Points
- Supports SMP and low-power code by exposing `omap_get_wakeupgen_base()` and secure-API availability.
- Writes SAR scratch data that ROM or resume code later consumes.
- Depends on `omap4-common.c` for SAR RAM mapping and on the GIC as its parent irq domain.

## Risks
- Interrupt masking state is split across WakeupGen and GIC; save/restore bugs can lose interrupts around deep idle transitions.
- SoC-specific bank counts and secure-context rules are encoded in runtime conditionals and easy to regress for less-tested families.
- The OMAP5 save path appears to store `AUX_CORE_BOOT_0` twice for boot0/boot1 offsets, which may be intentional firmware coupling or a maintenance hazard worth checking.

## Test/Build Signals
- `IRQCHIP_DECLARE` ties the file directly into DT boot.
- Warnings for invalid polarity and unsupported OMAP4430 ES1.0 provide runtime signals.
- Build behavior changes under `CONFIG_CPU_PM` and `CONFIG_HOTPLUG_CPU`.
