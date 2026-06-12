# Research: sources/linux/include/linux/reset/socfpga.h

## Purpose
This header declares the initialization entry point for SoCFPGA reset support. It is a minimal include used by architecture or platform initialization code.

## Important APIs/data structures
The single API is `void __init socfpga_reset_init(void);`. There are no structs, constants, or inline helpers.

## Control flow
The intended flow is early platform initialization calling `socfpga_reset_init()` once from init context. The function body is outside this header.

## Dependencies
The declaration uses the `__init` annotation, so include context must provide the annotation definition through standard kernel headers.

## Integration points
It integrates SoCFPGA platform boot code with the reset subsystem initialization implementation for that SoC family.

## Risks
The header is tiny; risk is mostly call-site ordering. Calling the init routine too late or omitting it can leave reset controllers unavailable to early devices.

## Test/build signals
Signals include successful SoCFPGA platform builds, link resolution for `socfpga_reset_init`, early boot logs showing reset initialization, and device probes that require reset controls.
