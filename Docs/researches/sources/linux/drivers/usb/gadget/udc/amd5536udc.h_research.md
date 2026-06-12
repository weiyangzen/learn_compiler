# Research: sources/linux/drivers/usb/gadget/udc/amd5536udc.h

## Purpose

`amd5536udc.h` defines the register layout, bitfields, DMA descriptor formats, device/endpoint state structures, module parameters, and shared declarations for the AMD5536/Synopsys USB 2.0 device controller driver.

## Important APIs and Data Structures

The file defines register offsets and masks for global CSRs, device config/control/status/interrupt registers, endpoint registers, FIFO regions, and setup/data DMA descriptors. `struct udc` is the controller object containing `usb_gadget`, endpoint array, driver pointer, register mappings, DMA pools, PCI/device integration, extcon/PHY state, and current USB config/interface/altsetting. `struct udc_ep` wraps each endpoint and request queue; `struct udc_request` wraps `usb_request` with DMA descriptor metadata.

## Control Flow

The header itself has no executable flow, but it shapes core driver behavior: probe code maps register blocks according to offsets, endpoint code programs `struct udc_ep_regs`, DMA paths allocate `udc_stp_dma` and `udc_data_dma`, and interrupt handlers decode status bits through the masks. Function declarations expose core operations to PCI/platform wrappers.

## Dependencies

It depends on extcon, USB chapter 9, and gadget headers. Runtime users also depend on DMA pools, register I/O, PCI/platform wrappers, and the Synopsys core implementation declared here.

## Integration Points

`amd5536udc_pci.c` includes this header to allocate and initialize `struct udc`. The shared declarations connect PCI probe/remove to core routines such as `udc_probe()`, `udc_irq()`, `init_dma_pools()`, and `udc_remove()`.

## Risks

Bitfield mistakes directly corrupt hardware programming. Packed and aligned DMA descriptors must match controller requirements. Module parameters such as `use_dma`, packet-per-buffer mode, descriptor update, and full-speed-only mode alter core paths globally.

## Test and Build Signals

Build the AMD5536 and Synopsys core drivers with DMA on/off parameter combinations. Hardware validation should cover EP0 setup handling, bulk/interrupt IN and OUT endpoints, full-speed-only mode, DMA descriptor ownership, stall recovery, and interrupt mask behavior.
