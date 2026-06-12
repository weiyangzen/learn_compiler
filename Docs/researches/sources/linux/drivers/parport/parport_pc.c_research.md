# Research: sources/linux/drivers/parport/parport_pc.c

## Purpose
`parport_pc.c` is the low-level driver for IBM PC-compatible parallel port hardware. It detects ISA, PnP, PCI, and platform-backed PC-style ports; probes SPP, bidirectional, EPP, ECP, FIFO, IRQ, and DMA capabilities; registers discovered ports with the parport sharing core; and supplies the `struct parport_operations` implementation used by higher-level parallel-port clients.

## Important APIs and Data Structures
- Exports `parport_pc_probe_port()` and `parport_pc_unregister_port()` for other drivers, notably combo PCI drivers that want the PC-style parport backend.
- `parport_pc_ops` is the operation table used by `struct parport`, with data/control/status accessors, IRQ controls, direction switching, state save/restore, and IEEE 1284 transfer hooks.
- `struct parport_pc_private` stores per-port PC hardware state, including cached control register bits, ECR presence, FIFO thresholds/depth, DMA buffer state, and the list node used by module cleanup.
- PCI-specific tables include `parport_pc_pci_tbl`, `cards[]`, `parport_pc_superio_info[]`, and enum values that map `driver_data` to BAR layout, mode masks, ECR writable masks, and optional chipset hooks.
- Module/kernel parameters populate `io[]`, `io_hi[]`, `irqval[]`, `dmaval[]`, and optional VIA `parport_init_mode`.

## Control Flow
Initialization starts in `parport_pc_init()`, parses module or boot parameters, registers a platform driver, then either probes user-specified I/O bases or calls `parport_pc_find_ports()`. Automatic discovery checks Super-I/O chips, PnP, non-PCI ISA locations, and then registers the PCI driver. The central `__parport_pc_probe_port()` creates a backing platform device when needed, allocates operations/private data, calls `parport_register_port()`, reserves I/O regions, detects ECR/EPP/SPP/PS2/ECP/IRQ/DMA features, requests IRQ/DMA resources, initializes hardware state, links the port into `ports_list`, and announces it to parport clients. PCI and PnP probe functions translate device resources into `__parport_pc_probe_port()` calls. Removal unregisters and unannounces the parport, frees IRQ/DMA/I/O resources, deletes the parport bus device, and releases private data.

## Dependencies
The file depends on the parport core (`linux/parport.h`, `linux/parport_pc.h`), low-level I/O primitives (`inb`, `outb`, `ins*`, `outs*`), PCI, PnP, platform-device APIs, optional ISA DMA APIs, architecture helpers from `asm/parport.h`, and IEEE 1284 helpers when configured. Build-time feature blocks are controlled by `CONFIG_PARPORT_1284`, `CONFIG_PARPORT_PC_FIFO`, `CONFIG_ISA_DMA_API`, `CONFIG_PCI`, `CONFIG_PNP`, `CONFIG_PARPORT_PC_SUPERIO`, and `CONFIG_X86_32`.

## Integration Points
Ports are published through `parport_register_port()` and `parport_announce_port()` in `share.c`, while removal uses `parport_remove_port()` and `parport_del_port()`. Interrupts use the shared `parport_irq_handler()`. PCI combo drivers can call the exported probe/unregister APIs. Hardware-specific discovery integrates with PCI and PnP core matching, platform devices for legacy ports, and proc/sysctl reporting through the parport core once announced.

## Risks
The driver touches legacy I/O ports directly and must avoid false positives, I/O-region conflicts, and unsafe ECR/EPP probing on quirky hardware. FIFO/DMA paths have timeout and residue handling risks, especially with ISA DMA constraints and bounce buffers. IRQ autoprobing can fail or misidentify shared lines, so the code falls back to polled mode. Several chipset tables encode vendor-specific BAR layouts and quirks; incorrect entries can bind wrong resources or disable modes. Cleanup must match every successful reservation and announcement to avoid dangling parport devices or leaked IRQ/DMA resources.

## Test and Build Signals
Useful build signals are configurations covering PCI, PnP, no-PCI, no-PnP, `CONFIG_PARPORT_1284`, FIFO/DMA, and module parameter parsing. Runtime validation signals include boot or module-load logs showing detected modes, IRQ/DMA fallback messages, successful `/proc/sys/dev/parport/parportN` registration, driver binding for PCI/PnP IDs, and clean unload with all entries removed from `ports_list`. Hardware tests should exercise SPP, EPP, ECP/FIFO, IRQ, DMA, and user-specified `io=`, `irq=`, and `dma=` parameters.
