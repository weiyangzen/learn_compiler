# Research: sources/linux/drivers/usb/renesas_usbhs/mod_host.c

## Purpose

This file implements the USB host-controller mode for Renesas USBHS. It wraps the USBHS pipe/FIFO engine in an HCD, emulates root-hub behavior, manages limited hardware device slots, maps host endpoints to reusable pipes, queues URBs, and handles host attach/detach/setup interrupts.

## Important APIs/Data Structures

`struct usbhsh_hpriv` embeds `struct usbhs_mod`, tracks the DCP pipe, software device slots, root port status, and setup ACK completion. `struct usbhsh_device` maps a USB device to a hardware device slot and endpoint list. `struct usbhsh_ep` maps a `usb_host_endpoint` to a USBHS pipe and maintains an attach reference count. `struct usbhsh_request` wraps a URB and `usbhs_pkt`.

The HCD operations are provided by `usbhsh_driver`, including URB enqueue/dequeue, endpoint disable, root hub status/control, and bus suspend/resume no-ops. Module entry points are `usbhs_mod_host_probe()` and `usbhs_mod_host_remove()`.

## Control Flow

Host probe creates an HCD, registers the host module, initializes port state and software device slots, and defers hardware access until start. Start adds the HCD, initializes FIFO/pipe state, configures reusable pipes for host direction heuristics, enables host system mode, and installs attach/detach/setup ACK/setup error IRQ callbacks.

URB enqueue verifies host running state, links the URB, attaches a software device slot when the USB core is addressing device zero, attaches endpoint metadata when needed, attaches a matching pipe, and queues either DCP control-stage packets or normal data packets. Control transfers send setup through USBREQ registers, wait for SACK/SIGN completion, queue optional data stage, then queue status stage. Normal transfers choose DMA pop for IN and DMA push for OUT.

Detach IRQ invalidates running state by restoring attach IRQ, updates root-port change bits, and force-pops all queued packets. Root hub control handles port power, reset, enable, change bits, status, and descriptor reporting for one root port.

## Dependencies

The file depends on USB HCD core APIs, USB device/URB definitions, common USBHS helpers, FIFO packet handlers, pipe allocation/configuration, interrupt dispatch from `mod.c`, and device-address programming from `common.c`.

## Integration Points

`common.c` starts/stops host mode on hotplug. `mod.c` dispatches attach, detach, SACK, SIGN, BRDY, and BEMP interrupts. `fifo.c` completes packets and calls `usbhsh_queue_done()`. `pipe.c` supplies reusable DCP and transfer pipes, sequence handling, and maxpacket/device selection updates.

## Risks

The hardware has limited device-address and pipe resources, so the software slot and pipe reuse logic must preserve DATA0/1 toggles correctly. Isochronous URBs are rejected. Setup stage waits synchronously for completion; missing SACK/SIGN would stall enqueue. Error paths around link, device attach, endpoint attach, and pipe attach must unwind without leaking URB/HCD references. Attach IRQ state is used as the running indicator, which is subtle.

## Test/Build Signals

Build coverage requires `CONFIG_USB_RENESAS_USBHS_HCD` and USB HCD core APIs. Runtime signals include "host probed", successful `usb_add_hcd()`, root hub port power/reset, attach/detach IRQs updating port change bits, URB completion/giveback, and no "no free usbhsh_device" or "pipe attach failed" errors under normal hub/device enumeration. Tests should cover low/full/high-speed devices, hubs, control transfers including SET_ADDRESS rewriting, bulk/interrupt IN/OUT, disconnect with active URBs, root hub reset, and endpoint disable.
