# Research: sources/linux/arch/alpha/kernel/sys_nautilus.c

## Purpose
Provides Alpha `Nautilus` platform support. The file combines simple IRQ setup with a more involved machine-check handler, board-specific PCI routing, teardown handling, and custom PCI memory discovery/freeing around the Irongate/Nautilus bridge layout.

## Important APIs/Data Structures
- `struct alpha_machine_vector nautilus_mv`: platform descriptor.
- Hooks: `nautilus_init_irq`, `nautilus_map_irq`, `nautilus_kill_arch`, `nautilus_machine_check`, `nautilus_init_pci`.
- Internal machine-check helper path: `naut_sys_machine_check`.
- Uses bridge structures updated during `nautilus_init_pci`.

## Control Flow
Boot registers `nautilus_mv`, which keeps the ISA interrupt path by default but may switch to `srm_device_interrupt` in `nautilus_init_irq`. `nautilus_machine_check` branches between EV6-style handling and Nautilus system-specific processing. `nautilus_init_pci` discovers the Irongate bridge topology, wires bridge `swizzle_irq`/`map_irq` callbacks from `alpha_mv`, and frees temporary memory once setup finishes. Shutdown flows call `nautilus_kill_arch`.

## Dependencies
- Linux reboot, memblock, and PCI support plus Alpha Irongate, EV6 machine-check, and low-level HWRPB headers.
- Shared helpers: `irongate_init_arch`, `common_init_rtc`, `srm_device_interrupt`, `isa_device_interrupt`, and bridge structures from the Alpha PCI layer.
- Memory-allocation and boot-memory APIs used during PCI bridge setup and cleanup.

## Integration Points
- `nautilus_mv` integrates with boot-time platform selection through `ALIAS_MV(nautilus)`.
- PCI bridge objects receive `alpha_mv.pci_swizzle` and `alpha_mv.pci_map_irq`, so this file sits between generic Alpha PCI setup and board-specific bridge metadata.
- Machine-check handling plugs into the arch-wide exception path.

## Risks
- The machine-check path is platform-critical and difficult to validate without fault injection on Nautilus hardware.
- `nautilus_init_pci` mutates bridge callbacks and frees setup memory, so ordering mistakes could leave dangling setup assumptions.
- The hard-coded IRQ mapping comment for UP1500/UP1000/UP1100 variants signals model-specific behavior that can drift.

## Test/Build Signals
- Build needs Irongate and EV6 support symbols.
- Runtime validation is successful PCI bridge discovery, correct IRQ routing on Nautilus-derived systems, and stable machine-check handling.
