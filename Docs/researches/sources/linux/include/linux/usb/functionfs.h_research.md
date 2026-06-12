# Research: sources/linux/include/linux/usb/functionfs.h

## Purpose
This header exposes FunctionFS UAPI definitions to kernel code through the Linux USB include namespace.

## Important APIs/Data Structures
It does not define new structures or functions. It includes `uapi/linux/usb/functionfs.h`, which contains FunctionFS descriptor and event ABI definitions.

## Control Flow
There is no control flow. The header is an include wrapper.

## Dependencies
It depends entirely on the FunctionFS UAPI header.

## Integration Points
Kernel gadget/function code includes this path when it needs FunctionFS ABI constants while keeping include paths consistent with other USB headers.

## Risks
Because it is only a wrapper, any ABI change must be made in UAPI, not here. Include guards prevent duplicate inclusion but do not add type isolation.

## Test/Build Signals
Signals include FunctionFS gadget builds and userspace ABI compatibility tests that include the UAPI definitions.
