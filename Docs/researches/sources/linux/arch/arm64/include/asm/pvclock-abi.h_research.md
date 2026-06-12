# Research: sources/linux/arch/arm64/include/asm/pvclock-abi.h

## Purpose
This header defines the arm64 ABI structure used for stolen-time accounting in paravirtualized clock interfaces.

## Important APIs/data structures
The only exported type is `struct pvclock_vcpu_stolen_time`, containing `revision`, `attributes`, `stolen_time`, and explicit padding to 64 bytes, with `__packed` applied.

## Control flow
There is no control flow. The header establishes a fixed memory layout matching the external ARM DEN0057A definition.

## Dependencies
It relies on the standard little-endian integer types and packing attributes available through normal kernel include context.

## Integration points
Paravirtualized timekeeping code and hypervisor interfaces use this structure to share stolen-time information between host and guest. Because the layout is externally specified, consumers must treat it as ABI rather than internal data.

## Risks
The risk is entirely layout-related. Any change to field order, alignment, endianness interpretation, or padding would break the hypervisor contract. The use of `__packed` and explicit padding shows that exact size is important.

## Test/build signals
Validation is mostly interoperability-driven: guests and hypervisors must agree on the 64-byte layout and field semantics. There are no local assertions in the header, so issues would appear as corrupted stolen-time accounting.
