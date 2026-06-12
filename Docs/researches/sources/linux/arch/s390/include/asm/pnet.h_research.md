# Research: sources/linux/arch/s390/include/asm/pnet.h

## Purpose
Declares the lookup hook for obtaining an IBM System z PNET ID from a device and port.

## Important APIs/data structures
The only API is `pnet_id_by_dev_port(struct device *dev, unsigned short port, u8 *pnetid)`.

## Control flow
This header is declaration-only. A caller supplies a device and port number and receives the associated PNET ID if one is available.

## Dependencies
Depends on generic device and type definitions.

## Integration points
Used by networking or I/O subsystems that need to map Linux device objects onto s390 PNET identities.

## Risks
The interface is small but likely firmware/topology backed, so callers must handle absence or failure cleanly rather than assuming every device/port has a PNET mapping.

## Test/build signals
Signals come from successful lookup on supported devices and graceful failure on unsupported ones. Build-time validation is only symbol resolution.
