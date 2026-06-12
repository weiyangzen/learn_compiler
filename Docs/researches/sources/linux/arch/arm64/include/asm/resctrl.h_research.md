# Research: sources/linux/arch/arm64/include/asm/resctrl.h

## Purpose
This is a thin bridge header that makes the arm64 MPAM interface visible to generic resctrl-related code.

## Important APIs/data structures
It exports no arm64-specific symbols of its own and simply includes `linux/arm_mpam.h`.

## Control flow
There is no control flow. The whole purpose is to provide an architecture-specific include point.

## Dependencies
Its only direct dependency is `linux/arm_mpam.h`.

## Integration points
Generic resource-control code includes `asm/resctrl.h` to pick up architecture support. On arm64, that routes integration through MPAM rather than introducing a separate resctrl contract here.

## Risks
Because it is just a forwarding include, the main risk is architectural drift if generic resctrl code expects arm64-specific declarations that are no longer provided by `linux/arm_mpam.h`.

## Test/build signals
Validation is compile-time: successful resctrl/MPAM-enabled builds show the include wiring is intact. Runtime behavior depends on the downstream MPAM implementation, not this header.
