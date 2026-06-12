# Research: sources/linux/drivers/usb/renesas_usbhs/pipe.h

## Purpose

This header declares the USBHS pipe abstraction and pipe-management APIs shared by pipe implementation, FIFO transfer code, and host/gadget modules.

## Important APIs/Data Structures

`struct usbhs_pipe` stores transfer type, owning `usbhs_priv`, selected FIFO, packet list, maxpacket, internal flags, current packet handler, and module-private endpoint pointer. `struct usbhs_pipe_info` stores the allocated pipe array, size, and DMA map/unmap callback used by FIFO DMA handlers.

The header declares allocation, free, probe/remove, direction/running queries, sequence control, clear, accessibility, stall, transfer-count, FIFO selection, config update, BFRE change, DCP allocation, control-transfer completion, and host DCP direction helpers.

## Control Flow

Host and gadget modules allocate or initialize pipes, set pipe handlers, and queue packets. FIFO code uses inline conversions such as `usbhs_pipe_to_priv()`, `usbhs_pipe_number()`, `usbhs_pipe_is_dcp()`, and `usbhs_pipe_to_fifo()` to manipulate hardware state during transfers.

## Dependencies

It includes `common.h` and `fifo.h`, creating a tightly coupled internal interface between pipe and packet abstractions. It depends on USB endpoint transfer type constants and the shared Renesas USBHS private state.

## Integration Points

`pipe.c` implements the declared functions. `fifo.c` relies on pipe state for packet execution. `mod_host.c` stores `struct usbhsh_ep` pointers in `pipe->mod_private`; `mod_gadget.c` stores `struct usbhsg_uep` pointers there. `common.c` holds the pipe info inside `struct usbhs_priv`.

## Risks

The header exposes mutable pipe fields directly to multiple modules, so misuse can bypass invariants enforced in `pipe.c`. `mod_private` has different concrete types in host and gadget mode. The `usbhs_pipe_is_busy()` macro aliases FIFO association, so "busy" means selected FIFO rather than general queued work. Circular header dependencies require careful include hygiene.

## Test/Build Signals

Build validation is that FIFO, pipe, host, gadget, and common objects compile together. Runtime validation is through successful endpoint-to-pipe assignment, FIFO selection/unselection, packet queue progression, and DCP control-transfer completion.
