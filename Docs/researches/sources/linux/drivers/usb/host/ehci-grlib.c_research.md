# Research: sources/linux/drivers/usb/host/ehci-grlib.c

## Purpose
This file provides the GRLIB GRUSBHC EHCI host-controller glue for LEON/GRLIB systems. It defines a static EHCI `hc_driver`, probes OF platform devices, determines controller endianness, and binds the shared EHCI core to GRLIB hardware.

## Important APIs and Data Structures
- `ehci_grlib_hc_driver` is a complete `struct hc_driver` table using generic EHCI callbacks such as `ehci_irq`, `ehci_setup`, `ehci_run`, `ehci_stop`, `ehci_urb_enqueue`, and `ehci_hub_control`.
- `GRUSBHC_HCIVERSION` is the expected capability-register version for one endian interpretation.
- `ehci_hcd_grlib_probe()` maps OF resources, creates the HCD, maps IRQ, sets endian flags, and adds the HCD.
- `ehci_hcd_grlib_remove()` removes the HCD and disposes the OF IRQ mapping.
- OF match names include `GAISLER_EHCI` and `01_026`.

## Control Flow
- Probe exits early if USB is disabled, resolves the MMIO resource with `of_address_to_resource()`, sets a DMA mask pointer, and creates an HCD named "GRUSBHC EHCI USB".
- It parses and maps the first OF IRQ, maps MMIO with `devm_ioremap_resource()`, assigns `ehci->caps`, and reads `hc_capbase`.
- If the read version does not equal `GRUSBHC_HCIVERSION`, it marks MMIO, descriptors, and capbase as big-endian.
- After `usb_add_hcd()` succeeds, it enables wakeup for the controller.
- Remove reverses the HCD registration and IRQ mapping.

## Dependencies
- This file is part of the `ehci-hcd.c` compile unit when `CONFIG_SPARC_LEON` includes it, so it depends on symbols and includes already present there.
- Uses OF address, IRQ, and platform helpers.
- Depends on generic EHCI core functions and data structures from `ehci.h` and `ehci-hcd.c`.

## Integration Points
- Integrated by source inclusion from `ehci-hcd.c`, not by an independent Makefile object in this subset.
- Registers `ehci_grlib_driver` through the `platform_drivers[]` array in `ehci-hcd.c` when enabled.
- Shares the global EHCI module init/exit path and debug infrastructure.
- OF firmware supplies memory and IRQ resources.

## Risks
- Endianness detection assumes the alternative interpretation of `hc_capbase` is enough to distinguish GRLIB variants.
- `irq_of_parse_and_map()` returning zero is treated as failure; IRQ disposal must only occur after successful mapping.
- Because this file is included into `ehci-hcd.c`, static symbol names share one translation unit with the EHCI core and other included platform drivers.
- DMA mask setup is minimal and tied to `coherent_dma_mask`; platforms with unusual DMA constraints need careful validation.

## Test and Build Signals
- Compile coverage requires `CONFIG_SPARC_LEON` with EHCI core support.
- Probe success should create a USB bus with product description "GRLIB GRUSBHC EHCI".
- Runtime validation should cover both native and big-endian register/descriptor interpretations.
- OF resource and IRQ mapping failures are the main early probe failure signals.
