# Research: sources/linux/drivers/usb/gadget/udc/aspeed-vhub/vhub.h

## Purpose

This header is the shared contract for the Aspeed virtual hub gadget driver. It defines vHub register offsets, bitfields, descriptor formats, core state structures, debug macros, a DMA ordering workaround, and cross-file function prototypes for core, EP0, hub, device, and generic endpoint code.

## Important APIs and Data Structures

- Register definitions cover root vHub registers, per-device registers, EP0 control bits, generic endpoint configuration and DMA registers, endpoint ACK/NACK interrupt masks, endpoint toggle controls, and descriptor-ring fields.
- `struct ast_vhub_desc` is the generic endpoint DMA descriptor used primarily for IN descriptor mode.
- `struct ast_vhub_req` wraps `struct usb_request` with queue linkage, descriptor progress (`act_count`, `last_desc`), active state, and an internal-request flag.
- `struct ast_vhub_ep` represents either EP0 or a generic endpoint. Its union stores EP0 control/setup registers and state, or EPn register base, global index, descriptor ring state, DMA config, chunk size, direction, type, stall, wedge, enable, and descriptor-mode flags.
- `struct ast_vhub_dev` represents one downstream gadget function connected to a vHub port.
- `struct ast_vhub_port` tracks USB hub port status and change bits plus the associated virtual device.
- `struct ast_vhub` holds global platform resources, EP0 buffers, hub EP0, port array, endpoint pool, suspend/wakeup/speed flags, descriptor copies, and string descriptor list.
- `enum std_req_rc` defines the internal result protocol for standard request handling: stall, complete, data, or delegate to the gadget driver.
- `vhub_dma_workaround()` enforces memory ordering for Aspeed hardware that can observe MMIO kicks before prior memory stores reach the device's DMA path.

## Control Flow

The header shapes the driver split. Core code owns request completion, allocation, queue nuking, and hardware initialization. EP0 code handles setup, ACK, reset, initialization, and small replies. Hub code handles upstream hub descriptors and hub-class behavior. Device code manages downstream gadget device lifecycle and standard device requests. EPn code handles generic endpoint ACKs, stall state, and endpoint allocation.

Most runtime paths flow through `struct ast_vhub` to a port, device, endpoint, and request. Hardware interrupts are decoded against root or per-device register bitfields, then routed to helpers declared here. EP0 and EPn code both use `ast_vhub_req` but interpret `last_desc` differently: EP0 and single-stage paths use any nonnegative value as last-packet state, while descriptor mode stores a concrete descriptor index.

## Dependencies

The header includes Linux USB core definitions and hub chapter 11 constants. It assumes kernel list, device, platform, clock, reset, DMA, MMIO, and workqueue types are available through including C files. The function declarations couple all Aspeed vHub translation units, especially `core.c`, `ep0.c`, `hub.c`, `dev.c`, and `epn.c`.

## Integration Points

This is the integration point between hardware register programming and the USB gadget framework. `struct ast_vhub_dev` embeds `struct usb_gadget`, and `struct ast_vhub_ep` embeds `struct usb_ep`, allowing the Linux gadget core to call endpoint operations while the driver retains hardware state. Descriptor structures in `struct ast_vhub` are consumed by hub request handling. Port state in `struct ast_vhub_port` bridges hub-class requests with downstream gadget device lifecycle.

## Risks

Bitfield definitions are hardware ABI. Any incorrect mask, shift, or offset can corrupt unrelated controller state. The DMA workaround is not optional on affected chips; removing or bypassing it can cause stale descriptors or stale IN data. Several comments indicate implementation assumptions, such as descriptor mode currently being used for IN endpoints and one request at a time in the descriptor ring. The shared `ast_vhub_ep` union requires callers to respect whether an endpoint is EP0 or EPn.

Debug macros depend on compile-time configuration and should not be relied on for behavior. Some register names preserve hardware naming quirks and typos, so mechanical renames can break consistency with existing code.

## Test and Build Signals

Build signals include all Aspeed vHub C files compiling against this header, no missing prototypes, and no structure field mismatches. Runtime signals include stable endpoint allocation, correct interrupt bit decoding, working EP0 replies, working generic endpoint transfer completion, and absence of DMA descriptor corruption under stress. Any change to register definitions should be validated with enumeration, control transfer tests, bulk or interrupt transfer tests, suspend/resume, remote wakeup, and hub port reset behavior.
