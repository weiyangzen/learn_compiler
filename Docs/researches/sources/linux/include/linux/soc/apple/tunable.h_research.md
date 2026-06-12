# Research: sources/linux/include/linux/soc/apple/tunable.h

## Purpose
Defines Apple Silicon hardware tunables: bootloader-provided MMIO patch lists that vary by device and should not be hardcoded in individual drivers.

## Important APIs/Data Structures
`struct apple_tunable` stores a counted flexible array of `{ offset, mask, value }` tuples. `devm_apple_tunable_parse()` parses a named device-tree property with resource bounds checking. `apple_tunable_apply()` applies a parsed tunable to an MMIO region.

## Control Flow
A driver parses tunables during probe, maps the target registers, and applies the tuple list before enabling the hardware block.

## Dependencies
Depends on device, device-node, resource, MMIO, and fixed-width types. The data format is supplied by firmware/device tree.

## Integration Points
Apple platform drivers use it to consume board-specific tuning data for hardware blocks such as display or media engines.

## Risks
Applying tunables to the wrong MMIO base can corrupt unrelated registers. Bounds checking depends on the resource matching the register range.

## Test/Build Signals
Build signals are Apple drivers using the parser/apply helpers. Runtime signals include successful property parse, no bounds failures, and hardware functioning after tunables are applied.
