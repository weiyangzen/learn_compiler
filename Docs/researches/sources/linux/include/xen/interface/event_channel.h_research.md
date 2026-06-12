# Research: sources/linux/include/xen/interface/event_channel.h

## Purpose
This public Xen ABI header defines event-channel hypercall operation numbers, payload structures, status values, and shared-memory layouts for the 2-level and FIFO event-channel ABIs.

## Important APIs/Data Structures
`evtchn_port_t` names event-channel ports. Operation structures include allocation, interdomain binding, VIRQ/PIRQ/IPI binding, close, send, status, vCPU binding, unmask, reset, FIFO control initialization, FIFO array expansion, and priority setting. `struct evtchn_op` is the legacy union wrapper for several operations. Status constants describe closed, unbound, interdomain, PIRQ, VIRQ, and IPI channels. FIFO definitions include priority range, event word bits, link masks, maximum channel count, and `struct evtchn_fifo_control_block` with ready state and per-priority heads.

## Control Flow
Guests issue event-channel hypercalls with one of the `EVTCHNOP_*` commands and the matching structure. Channels are allocated or bound, notified with `EVTCHNOP_send`, masked/unmasked through event ABI state, queried by status, rebound to vCPUs, closed, or reset. FIFO ABI setup initializes a per-vCPU control block and expands an event array as needed.

## Dependencies
It includes `<xen/interface/xen.h>` for domain IDs, guest-handle macros, and Xen integer types. It is an ABI header shared by guest kernels and Xen/tooling.

## Integration Points
It integrates Xen's event delivery mechanism with Linux IRQ binding, xenbus devices, virtual interrupts, IPIs, physical IRQs, interdomain notifications, and FIFO event priority scheduling.

## Risks
Operation structures contain IN/OUT fields and must be initialized correctly before hypercalls. Privilege rules differ for remote domains, PIRQ binding, status queries, and reset. FIFO event words are bit-packed; incorrect atomic manipulation of pending/masked/linked/busy bits can lose notifications.

## Test/Build Signals
Build signals include Xen event clients compiling with these ABI structures. Runtime signals include successful channel allocation/binding, send/receive delivery, status reporting expected channel types, FIFO control initialization, and priority ordering when FIFO events are enabled.
