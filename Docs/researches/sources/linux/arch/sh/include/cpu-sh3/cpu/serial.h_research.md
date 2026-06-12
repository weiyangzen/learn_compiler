# Research: sources/linux/arch/sh/include/cpu-sh3/cpu/serial.h

## Purpose
Defines SH3 serial controller register layout and channel constants.

## Important APIs/Data Structures
- Important macros and constants include `__CPU_SH3_SERIAL_H`.
- Direct include dependencies visible in the file are `<linux/serial_sci.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.
- Most behavior is declarative; runtime code elsewhere interprets these register offsets, bit definitions, or IDs when programming the hardware block.

## Dependencies
- Direct include dependencies are `<linux/serial_sci.h>`.
- Cross-file linkage is visible through extern declarations like `sh770x_sci_port_ops`, `sh7710_sci_port_ops`, `sh7720_sci_port_ops`.
- CPU-family headers in this subtree are typically consumed through higher-level `asm/` selector headers, so they depend on the active SH CPU family chosen at build time.

## Integration Points
- This CPU-specific header feeds the SH architecture selector headers, board support code, or drivers for the matching SoC family.
- The definitions here are typically consumed by architecture setup code or platform drivers that program the named hardware block.

## Risks
- Register-definition errors are difficult to validate without the exact target hardware and often fail as hangs or nonresponsive peripherals.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `__CPU_SH3_SERIAL_H` without falling back to generic definitions.
- File shape signal: this header is 11 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
