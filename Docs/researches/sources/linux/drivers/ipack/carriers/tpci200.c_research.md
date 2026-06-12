# Research: sources/linux/drivers/ipack/carriers/tpci200.c

## Purpose
This file implements the TEWS TPCI-200 PCI carrier driver, exposing each physical IndustryPack slot as an `ipack_device` and providing carrier bus operations for IRQs, slot clocks, error status, timeout status, and memory spaces.

## Important APIs/data structures
The driver uses `struct tpci200_board`, `struct tpci200_slot`, `struct tpci200_infos`, and `struct slot_irq` from `tpci200.h`. Important routines include `tpci200_pci_probe()`, `tpci200_pci_remove()`, `tpci200_install()`, `tpci200_register()`, `tpci200_create_device()`, `tpci200_request_irq()`, `tpci200_free_irq()`, `tpci200_get_clockrate()`, `tpci200_set_clockrate()`, `tpci200_get_error()`, `tpci200_get_timeout()`, and `tpci200_reset_timeout()`. `tpci200_bus_ops` is the IndustryPack bus operation table.

## Control flow
PCI probe enables the device, requests BARs, maps configuration and IPack windows, registers an IPack bus, creates slot devices, and requests the shared PCI interrupt. Interrupt handling reads carrier status, filters slot interrupt bits, and dispatches registered slot handlers. IPack devices call bus ops to request/free slot IRQs and adjust per-slot clock/error/timeout settings. Removal unregisters IPack devices, releases IRQs, unmaps BARs, unregisters the bus, and disables PCI resources.

## Dependencies
The file depends on PCI core, Linux module/slab helpers, MMIO accessors, and the IPack bus API. Hardware register layout, IDs, BAR numbers, and masks come from `tpci200.h`.

## Integration points
It registers `tpci200_pci_drv` through `module_pci_driver()` and exposes TPCI-200 slots to IPack client drivers via `ipack_bus_register()`, `ipack_device_init()`, and `ipack_device_add()`.

## Risks
Shared interrupt dispatch, endian-sensitive register access, BAR mapping offsets, and slot lifetime cleanup are key risks. Error and timeout bits are per-slot and must be cleared without affecting other slots. Carrier removal must avoid leaving IPack child devices with stale space pointers or IRQ callbacks.

## Test/build signals
Build requires `CONFIG_BOARD_TPCI200` plus PCI and IPack bus support. Runtime signals include PCI ID match, successful BAR maps, bus registration, four slot devices appearing, client IRQ request/free success, and clean teardown with no leaked mappings or IRQ handlers.
