# Research: sources/linux/arch/sparc/kernel/pcic.c

## Purpose
Implements support for the MicroSPARC-IIep `PCIC` PCI controller used on sun4m-era systems. It covers MMIO config-space access, PROM-driven controller discovery, hard-coded interrupt routing, bus fixups, timer hookup, NMI handling, and a simple IRQ chip.

## Important APIs/data structures
- Routing tables: `struct pcic_ca2irq`, `struct pcic_sn2list`, and several system-specific interrupt maps.
- Config-space accessors: `pcic_read_config_dword()`, `pcic_read_config()`, `pcic_write_config_dword()`, `pcic_write_config()`, exported through `pcic_ops`.
- Probe/init path: `pcic_probe()`, `pcic_pbm_scan_bus()`, `pcic_init()`, `pcic_present()`.
- Device fixups: `pdev_to_pnode()`, `pcic_map_pci_device()`, `pcic_fill_irq()`, `pcibios_fixup_bus()`.
- Timer/NMI/IRQ support: `pci_time_init()`, `pcic_nmi()`, `pcic_mask_irq()`, `pcic_unmask_irq()`, `pcic_startup_irq()`, `pcic_build_device_irq()`, `sun4m_pci_init_IRQ()`.
- Global controller state: `pcic0`, `pcic0_up`, `pcic_regs`, speculative-trap flags.

## Control flow
- `pcic_probe()` runs early to find the PROM `pci` node, map controller/config/IO windows, patch in the PCIC NMI trap handler, and choose an interrupt-routing table based on the root-node `name`.
- `pcic_init()` later disables IOTLB translation, expands PCI memory mapping, and scans bus 0 with `pci_scan_bus()`.
- `pcibios_fixup_bus()` decorates each enumerated device with PROM-node cookies, rewrites low I/O BARs into directly usable memory-mapped addresses, and assigns IRQs using hard-coded routing plus controller register programming.
- Timer support uses PCIC system counter registers to expose a clocksource/clockevent path and requests the timer IRQ.
- NMI handling distinguishes expected speculative PIO faults from fatal unexpected conditions.

## Dependencies
- SPARC PROM APIs, sun4m timer/IRQ configuration, low-level MMIO helpers, Linux PCI core.
- Internal headers `kernel.h` and `irq.h`.

## Integration points
- Provides the sun4m PCI implementation rather than the sparc64 PBM framework.
- Hooks `sparc_config.build_device_irq`, `clear_clock_irq`, and `load_profile_irq`.
- Device drivers on these systems rely on `pcibios_fixup_bus()` for usable BARs and IRQs.

## Risks
- Interrupt routing is deliberately hard-coded per machine model because PROM data is considered unusable; unsupported models may boot with broken device IRQs.
- Several fatal paths call `prom_halt()` or spin forever on impossible conditions.
- I/O BAR “fixup” rewrites resources into a fixed mapped region and leaves a warning for >64 KiB I/O windows.
- This code assumes only one PCIC and one non-SMP IIep system.

## Test/build signals
- Probe-time printk output identifies unknown systems and mapping failures.
- Successful timer IRQ registration and PCI enumeration are the main runtime signals.
- No automated tests exist; correctness is tightly coupled to specific legacy hardware.
