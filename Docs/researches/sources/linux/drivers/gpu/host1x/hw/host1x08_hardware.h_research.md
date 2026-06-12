# Research: sources/linux/drivers/gpu/host1x/hw/host1x08_hardware.h

## Purpose
Aggregates all register and opcode definitions needed to build host1x08 hardware helper instantiations.

## Important APIs/data structures
Provides a guarded include surface for channel/uclass/VM/hypervisor/common register headers plus opcodes.

## Control flow
`host1x08.c` includes this file before defining `HOST1X_HW` and including the shared hardware code, so macro names resolve to this generation's register layout.

## Dependencies
Depends on Linux integer and bit helper types, generation-specific `hw_host1x*` headers, and `opcodes.h`.

## Integration points
This header is the compile-time binding between shared hardware code and per-generation register maps.

## Risks
Missing or wrong sub-header inclusion causes shared code to use unavailable or incorrect register definitions.

## Test/build signals
Build success across the included shared hardware files validates that the aggregate exposes the required register macros.
