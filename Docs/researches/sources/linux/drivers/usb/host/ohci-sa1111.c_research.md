# Research: sources/linux/drivers/usb/host/ohci-sa1111.c

## Purpose
`ohci-sa1111.c` is bus glue for the SA-1111 companion chip OHCI controller. It defines SA1111-specific reset/power sequencing, local-memory bounce-buffer setup for DMA errata, and a `sa1111_driver` around the shared OHCI core.

## Important APIs/data structures
- SA1111 USB register offsets and `USB_RESET_*`/`USB_STATUS_*` bit macros describe chip-specific reset and status behavior.
- `ohci_sa1111_hc_driver` is a complete HCD driver using shared OHCI callbacks with SA1111 reset/start hooks.
- `sa1111_start_hc()` and `sa1111_stop_hc()` control reset lines and `sa1111_enable_device()`/`sa1111_disable_device()`.
- `usb_hcd_setup_local_mem()` configures a local bounce buffer for SA1111 DMA constraints.

## Control flow
Probe checks USB disablement, creates the HCD, records SA1111 resources, obtains the device IRQ, sets up local memory, reserves the register region, points `hcd->regs` at `dev->mapbase`, starts the controller, and calls `usb_add_hcd()`. Remove removes the HCD, stops the controller, releases the memory region, and drops the HCD. Shutdown calls the HCD shutdown callback and stops hardware if still accessible.

## Dependencies
Depends on SA1111 bus APIs and machine detection, shared OHCI internals, USB HCD local-memory support, and platform resource management.

## Integration points
Conditionally included by `ohci-hcd.c` for SA1100/SA1111 builds. It uses shared queue, hub, IRQ, PM, and stop/shutdown functions after chip-level setup.

## Risks
DMA limitations are severe; the local-memory workaround is required for reliable transfers. The code relies on SA1111 core code to have set a correct DMA mask. Assabet-specific power sense/control polarity changes affect root-hub power behavior. Edge-triggered interrupt behavior affects the generic `IRQ_NOTMINE` policy in `ohci-hcd.c`.

## Test/build signals
Build requires `CONFIG_SA1111`; otherwise this file intentionally errors. Runtime signals include successful local-memory setup, stable DMA transfers through the bounce area, correct reset line sequencing, clean shutdown, and full/low-speed enumeration on SA1111 hardware.
