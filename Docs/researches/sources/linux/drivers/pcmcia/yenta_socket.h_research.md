# Research: sources/linux/drivers/pcmcia/yenta_socket.h

## Purpose
Defines CardBus socket register offsets, bit fields, Yenta power flags, vendor override interface, and the main Yenta socket state structure.

## Important APIs/data structures
Constants cover CardBus socket event/mask/state/force/control/power registers, bridge base/limit/control config offsets, legacy mode base, and ExCA memory page extension. `struct cardbus_type` groups override/save/restore/init callbacks. `struct yenta_socket` stores PCI device, IRQs, MMIO base, poll timer, embedded `pcmcia_socket`, type pointer, flags, probe status, private vendor storage, and saved PCI state.

## Control flow
The header has no executable flow except type definitions and constants. `yenta_socket.c` uses these definitions to implement register IO, probing, callbacks, and vendor dispatch.

## Dependencies
Includes `<asm/io.h>` and expects PCMCIA and PCI types from including C files. Vendor headers such as `ti113x.h` and `ricoh.h` rely on this header being included first.

## Integration points
This is the internal contract between generic Yenta code and vendor-specific override headers. The embedded `pcmcia_socket` connects PCI bridge state to the PCMCIA core.

## Risks
Private vendor storage is a raw eight-word array with index conventions defined in vendor headers. Bit definitions must match the CardBus specification; wrong masks would affect power, detection, or event clearing.

## Test/build signals
Compile success of `yenta_socket.c` and enabled vendor headers validates structure layout and constants. Runtime validation is through Yenta probe and correct register dump/status behavior.
