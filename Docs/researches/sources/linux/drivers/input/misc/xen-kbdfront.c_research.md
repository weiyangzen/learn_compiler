# Research: sources/linux/drivers/input/misc/xen-kbdfront.c

## Purpose
Xen paravirtual keyboard, pointer, and multitouch frontend. It creates virtual input devices and consumes events from a shared Xen ring supplied by the backend.

## Important APIs/Data Structures
`struct xenkbd_info` stores keyboard/pointer/MT input devices, shared `xenkbd_page`, grant reference, IRQ, xenbus device, phys string, and current MT contact. Event handlers decode `xenkbd_motion`, `xenkbd_position`, `xenkbd_key`, and `xenkbd_mtouch`. `ptr_size` module parameter sets default pointer dimensions.

## Control Flow
Init registers the xenbus frontend only in non-dom0 Xen PV environments. Probe allocates the shared page, reads backend feature flags, creates enabled input devices, requests absolute pointer/MT features when available, registers devices, then connects backend by granting the page, allocating an event channel, binding IRQ handler, and writing ring/event data to xenstore. The IRQ handler drains producer/consumer ring entries with barriers, dispatches events, updates `in_cons`, and notifies the backend. Resume reconnects; remove disconnects and unregisters devices.

## Dependencies
Depends on Xen hypervisor, xenbus, event channels, grant tables, Xen keyboard/fb interface definitions, input core, and MT helpers.

## Integration Points
Frontend xenstore fields negotiate keyboard, pointer, absolute pointer, and multitouch features. It exposes up to three Linux input devices.

## Risks
`xenkbd_handle_key_event()` tests `info->ptr->keybit` before checking that `ptr` exists, so keyboard-only configurations may be risky. Ring handling depends on memory barriers and trusted backend producer indexes. Feature negotiation failure downgrades capabilities.

## Test/Build Signals
Build requires Xen frontend support. Runtime tests should cover keyboard-only, pointer-only, absolute pointer, relative wheel, multitouch slots, xenbus reconnect/resume, backend close, and ring event ordering.
