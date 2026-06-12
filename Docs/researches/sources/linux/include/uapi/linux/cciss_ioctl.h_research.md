# Research: sources/linux/include/uapi/linux/cciss_ioctl.h

## Purpose
This header defines ioctl numbers and user-space payload structures for managing legacy `cciss` Smart Array controllers and logical volumes.

## Important APIs/data structures
The header includes structures for controller information, logical volume information, PCI info, host/controller pass-through command payloads, and Big Passthru variants. Ioctl macros expose operations such as getting geometry/controller info, rescanning disks, deregistering disks, registering/deregistering targets, and sending passthrough commands using structures from `cciss_defs.h`.

## Control flow
User space opens a cciss device and issues ioctl calls. Simple queries return information structures, while passthrough ioctls submit a command block and data buffer to the controller and return status/error details.

## Dependencies
It depends on `linux/types.h`, `linux/ioctl.h`, and `linux/cciss_defs.h` for command packet definitions.

## Integration points
The file is used by legacy HP array management tools and by test utilities that need direct controller operations beyond normal block I/O. It ties high-level ioctl numbers to low-level cciss command descriptors.

## Risks
Passthrough ioctls can send controller commands with destructive effects, so callers must validate CDBs and direction/length fields. Pointer-bearing structures require compat handling. The hardware/driver stack is legacy, so test environments may be rare.

## Test/build signals
Build signals include compiling old cciss utilities. Runtime smoke tests should prefer read-only identify/status ioctls, verify structure sizes, and avoid write, format, or array-reconfiguration commands unless running in a controlled hardware lab.
