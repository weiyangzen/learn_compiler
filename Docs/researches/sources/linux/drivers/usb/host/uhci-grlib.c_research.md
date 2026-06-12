# Research: sources/linux/drivers/usb/host/uhci-grlib.c

## Purpose
`uhci-grlib.c` is UHCI bus glue for the GRLIB GRUSBHC controller on SPARC/LEON systems. It adapts the common UHCI core to an Open Firmware platform device, memory-mapped registers, optional big-endian register/descriptor format, and OF IRQ/resource discovery.

## Important APIs and Data Structures
- `uhci_grlib_init()` detects endian mode, counts root-hub ports, installs generic reset callbacks, and resets the controller if necessary.
- `uhci_grlib_hc_driver` is the GRLIB-specific `struct hc_driver` using common UHCI core callbacks.
- `uhci_hcd_grlib_probe()` creates the HCD, maps OF resources, maps IRQs, and calls `usb_add_hcd()`.
- `uhci_hcd_grlib_remove()` and `uhci_hcd_grlib_shutdown()` remove or quiesce the controller.
- `uhci_hcd_grlib_of_match` matches `GAISLER_UHCI` and `01_027`.
- `uhci_grlib_driver` is the platform driver textually included by the UHCI core.

## Control Flow
Probe rejects disabled USB, converts the first OF address to a resource, sets a DMA mask pointer, creates a USB HCD with GRLIB callbacks, records resource start/length, parses and maps the OF IRQ, maps registers with `devm_ioremap_resource()`, stores the MMIO base in `uhci->regs`, and adds the HCD. During HCD reset, `uhci_grlib_init()` reads `USBPORTSC1`; if the expected bit 7 is not observed through the default accessor, it enables both big-endian MMIO and descriptor handling. Removal removes the HCD, disposes the IRQ mapping, and releases the HCD.

## Dependencies
The file depends on Open Firmware address/IRQ helpers, platform-device APIs, usbcore HCD APIs, common UHCI core functions and structures, and conditional UHCI big-endian support in `uhci-hcd.h`. It is normally included into `uhci-hcd.c` under `CONFIG_SPARC_LEON`.

## Integration Points
The GRLIB `hc_driver` delegates URB, hub, frame, IRQ, start/stop, and PM operations to the common UHCI implementation. It contributes the `PLATFORM_DRIVER` selected by `uhci-hcd.c` for module init and cleanup. The endian flags influence all UHCI register and descriptor accessors through `uhci-hcd.h`.

## Risks
Endian detection depends on a heuristic read of `USBPORTSC1` bit 7. Incorrect detection would corrupt register or descriptor interpretation. Probe uses OF IRQ mapping and must dispose it on failure/removal. Shutdown calls `uhci_hc_died()` without taking the UHCI lock by design, so it assumes the same crash/kexec constraints as other UHCI shutdown paths.

## Test and Build Signals
Build requires `CONFIG_SPARC_LEON`, OF platform support, and UHCI non-PCI/MMIO support. Runtime signals include matching the OF compatible/name, successful `irq_of_parse_and_map()`, MMIO mapping, HCD registration, correct port count, and stable enumeration on both little- and big-endian GRUSBHC configurations.
