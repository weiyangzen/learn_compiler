# Research: sources/linux/drivers/usb/gadget/udc/fsl_usb2_udc.h

## Purpose

This header is the hardware and private-driver contract for the Freescale USB2 device controller driver in `fsl_udc_core.c`. It describes the USB DR register layout, bit fields, EHCI-like device queue heads and transfer descriptors, driver-private endpoint/request/controller objects, and helper macros for translating gadget endpoints into hardware pipes.

## Important APIs and Data Structures

- `struct usb_dr_device` maps the device-mode USB DR register block, including command/status/interrupt registers, frame index, device address, endpoint list address, port status, OTG status, USB mode, setup status, endpoint prime/flush/status/complete, and endpoint control registers.
- `struct usb_dr_host` maps the corresponding host-mode register layout for the shared dual-role block, although the UDC driver uses device mode.
- `struct usb_sys_interface` maps optional non-EHCI system interface registers such as snoop controls and general control.
- EP0 state constants include `WAIT_FOR_SETUP`, `DATA_STATE_XMIT`, `DATA_STATE_NEED_ZLP`, `WAIT_FOR_OUT_STATUS`, and `DATA_STATE_RECV`.
- Register bit macros cover controller reset/run, interrupt causes/enables, device address, port speed/PHY/test mode, OTG status, USB mode, endpoint setup, endpoint control, snooping, and sysif control.
- `struct ep_queue_head` is the hardware dQH layout with capabilities, current/next dTD pointers, transfer status, page pointers, and the 8-byte setup buffer.
- `struct ep_td_struct` is the hardware dTD layout plus software-only DMA and virtual next-pointer fields.
- `struct fsl_req`, `struct fsl_ep`, and `struct fsl_udc` are the private software wrappers around `usb_request`, `usb_ep`, and `usb_gadget`.
- Helper macros include `ep_index()`, `ep_maxpacket()`, `ep_is_in()`, `get_ep_by_pipe()`, `get_pipe_by_windex()`, `get_pipe_by_ep()`, and `get_qh_by_ep()`.

## Control Flow

The header does not execute control flow, but it encodes assumptions used by the C file. Endpoint pipes are modeled as `epnum * 2 + direction`, with OUT as 0 and IN as 1. EP0 is special: the software has one `struct fsl_ep`, but hardware has separate OUT and IN queue heads, so `get_ep_by_pipe()` maps pipe 1 back to `eps[0]` and `get_qh_by_ep()` selects queue head 0 or 1 from `udc->ep0_dir`.

The queue descriptor macros define how `fsl_udc_core.c` builds dQHs and dTDs: queue-head max packet length, interrupt-on-setup, zero-length termination, next-pointer termination, active/halt status, dTD active/IOC/error bits, transfer length position, descriptor address masks, and alignment constraints.

Controller state in `struct fsl_udc` supports the lifecycle from probe to remove: gadget object, function driver pointer, platform data, endpoint array, IRQ, lock, optional USB PHY, connection state flags, queue-head memory, EP0 status request, dTD pool, PHY mode, reset/resume/USB state, EP0 state/direction, and pending USB address.

## Dependencies

- Includes Linux USB Chapter 9 and gadget definitions for descriptor, request, endpoint, gadget, and USB state types.
- Relies on Freescale platform type `enum fsl_usb2_phy_modes` and `struct fsl_usb2_platform_data` from the platform header included by the C file.
- Hardware-visible structures depend on DMA-coherent memory and exact register/descriptor layout compatibility with the Freescale USB DR block.
- The helper macros assume endpoint descriptors are already assigned for normal endpoints and that EP0 direction is tracked separately.

## Integration Points

- `fsl_udc_core.c` includes this header to program every register and to allocate/manipulate all private objects.
- Platform code and device-tree matching feed runtime values that influence fields represented here, especially PHY mode, system-interface register availability, endian mode, and controller version.
- Linux gadget core interacts with the embedded `struct usb_gadget`, `struct usb_ep`, and `struct usb_request` objects inside the private structures.
- Hardware reads `struct ep_queue_head` and `struct ep_td_struct` directly through DMA addresses, so these layouts are integration points with silicon as much as with C code.

## Risks

- Register and descriptor layouts must remain exact. Field reordering, packing changes, or type-size changes can break MMIO or DMA semantics.
- `endptctrl[6]` encodes a fixed register array size in the map; code that supports controllers with more endpoints must ensure it does not overrun the register layout.
- `ep_index()` depends on `EP->ep.desc`; callers must avoid using it for unconfigured non-control endpoints.
- EP0 helper behavior is non-obvious because pipe 1 maps to `eps[0]` while queue head selection depends on `ep0_dir`.
- The header defines `DATA_STATE_NEED_ZLP`, but the C file primarily uses explicit request zero handling and does not appear to rely on that state.

## Test and Build Signals

- Compile with the Freescale UDC C file to catch type, macro, and helper assumptions; this header is not independently buildable.
- Sparse or compiler warnings around MMIO pointer types and endian conversions are important because the hardware fields are raw `u32` and the C file overlays endian accessors.
- Runtime validation comes from successful descriptor allocation, endpoint queue-head base programming, EP0 setup packet reads, and correct request completion without descriptor status errors.
- Regression tests should include EP0 IN and OUT directions because they exercise the special pipe-to-endpoint and queue-head mapping helpers.
