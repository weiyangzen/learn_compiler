# Research: sources/linux/arch/s390/include/uapi/asm/sthyi.h

## Purpose
This header exports the current UAPI constant for the `STHYI` function-code namespace used by s390 hypervisor-information interfaces.

## Important APIs/data structures
Its only symbol is `STHYI_FC_CP_IFL_CAP`, currently defined as function code `0`.

## Control flow
There is no runtime logic. Callers use the macro as a named selector when building a higher-level `STHYI` request through other interfaces.

## Dependencies
The file is self-contained.

## Integration points
It integrates with s390 code that issues or decodes `STHYI` requests, typically via kernel or userspace layers that already know the surrounding instruction or ioctl interface.

## Risks
Because the file is just a numeric selector, the main risk is under-documentation: consumers must know the broader `STHYI` calling convention from elsewhere. Any future expansion would add ABI constants to what is currently a tiny surface.

## Test/build signals
There are no tests. Inclusion success and consistent numeric use across callers are the only immediate signals.
