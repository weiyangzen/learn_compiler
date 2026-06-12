# Research: sources/linux/arch/alpha/kernel/sys_titan.c

## Purpose
Provides Alpha `Titan` and `Privateer` support. The file combines interrupt routing and affinity programming, legacy IRQ initialization, late platform setup, PCI routing, and machine-vector registration for Titan-derived systems.

## Important APIs/Data Structures
- `struct alpha_machine_vector titan_mv` and `privateer_mv`.
- IRQ control: `titan_update_irq_hw`, `titan_enable_irq`, `titan_disable_irq`, `titan_cpu_set_irq_affinity`.
- Dispatch/init: `titan_device_interrupt`, `titan_srm_device_interrupt`, `init_titan_irqs`, `titan_init_irq`, `titan_legacy_init_irq`, `titan_dispatch_irqs`, `titan_late_init`.
- PCI hooks: `titan_map_irq`, `titan_init_pci`, `privateer_init_pci`.

## Control Flow
Boot enters `titan_legacy_init_irq`, which sets up legacy IRQ state, then calls `titan_init_irq` to choose the interrupt dispatcher based on SRM and runtime availability. `titan_late_init` performs deferred platform setup before PCI initialization completes. At runtime, interrupt vectors may flow through `titan_dispatch_irqs` and then into the selected device dispatcher; affinity changes program the hardware via `titan_cpu_set_irq_affinity`. PCI probing uses `titan_map_irq`, while `privateer_mv` differs mainly in machine-check and PCI-init hooks.

## Dependencies
- Linux PCI/kernel headers and Alpha Titan support plus shared AGP info.
- Shared hooks: `titan_machine_check`, `privateer_machine_check`, `titan_init_arch`, `titan_kill_arch`, `common_init_rtc`, `common_swizzle`, `common_init_pci`.
- Global `alpha_mv` mutation and SRM state affect which interrupt path is active.

## Integration Points
- Platform selection uses `ALIAS_MV(titan)` for Titan; `Privateer` is compiled alongside and selected explicitly by setup code.
- Generic IRQ infrastructure uses the affinity and mask callbacks.
- PCI and AGP initialization rely on the machine-vector fields.

## Risks
- `titan_device_interrupt` is explicitly marked "NOT IMPLEMENTED YET", so the usable path appears to depend on SRM or higher-level dispatch behavior; that is a major platform maintenance hazard.
- Legacy init and late init increase ordering sensitivity.
- Affinity programming is CPU-targeted hardware state, which is hard to validate without SMP Titan hardware.

## Test/Build Signals
- Build requires Titan platform and AGP support.
- Runtime signals are successful Titan/Privateer boot, correct IRQ dispatch under expected firmware, working PCI routing, and CPU affinity changes taking effect.
