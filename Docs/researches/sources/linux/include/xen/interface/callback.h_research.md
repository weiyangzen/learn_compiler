# Research: sources/linux/include/xen/interface/callback.h

## Purpose
This public Xen ABI header defines callback registration operation numbers, callback types, flags, and argument structures used by guests to register or unregister upcall entry points with Xen.

## Important APIs/Data Structures
Callback type macros include event, failsafe, syscall, deprecated sysenter, NMI, sysenter, and syscall32 variants. `CALLBACKF_mask_events` describes registration flags. `CALLBACKOP_register` uses `struct callback_register` with callback type, address, and flags; `CALLBACKOP_unregister` uses `struct callback_unregister` with the callback type.

## Control Flow
A guest builds a `callback_register` for the desired callback type and passes it to the callback hypercall operation. To remove a callback, it passes `callback_unregister`. Xen uses the registered address to deliver events, failsafe entries, NMIs, or syscall-related callbacks according to architecture rules.

## Dependencies
It includes `<xen/interface/xen.h>` for ABI types. The actual hypercall declaration is elsewhere; this file only defines public operation payloads.

## Integration Points
It integrates guest low-level entry code with Xen event/upcall delivery and x86 syscall/failsafe/NMI callback mechanisms.

## Risks
The header is architecture-heavy, and several callback types are x86-specific or deprecated. Wrong callback addresses or flags can prevent event delivery or mask events unexpectedly. ABI structure layout must remain stable for Xen compatibility.

## Test/Build Signals
Build signals include public Xen interface users compiling with these operation structures. Runtime signals include callback registration hypercalls succeeding and Xen delivering events to the registered entry point.
