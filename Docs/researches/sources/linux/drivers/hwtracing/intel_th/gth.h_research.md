# Research: sources/linux/drivers/hwtracing/intel_th/gth.h

## Purpose
`gth.h` defines Global Trace Hub register offsets, output-parameter identifiers, and bit fields used by the GTH switch driver.

## Important APIs/data structures
- `enum intel_th_output_parm` names configurable/readable output fields: port type, null packet generation, drop, reset, flush, and maintenance frequency.
- Register constants cover GTH output config, software destinations, global software destination, STP maintenance registers, source control, status, destination override, scratchpads, TSCU, and CTS.
- Bit macros define TSCU resync, CTS trigger setup, CTS state encoding, and wait-loop depths.

## Control flow
This header has no direct execution. Its constants drive register reads/writes in `gth.c`: reset loops, sysfs get/set paths, output enable/disable, and trigger-based window switching.

## Dependencies
It depends on standard kernel `BIT()` availability through including code. The semantic dependency is the Intel TH GTH hardware register layout.

## Integration points
`gth.c` uses every group of constants here. `intel_th.h` defines controller-wide register windows and scratchpad bits, while this file defines offsets inside the GTH/TSCU/CTS window.

## Risks
Register offsets are hardware ABI. Incorrect values can route trace data to the wrong destination, fail to reset outputs, or break CTS-triggered multiblock switching. Wait-loop constants determine how long the driver tolerates hardware delays before logging a timeout.

## Test/build signals
Successful compilation of `gth.c` validates names and masks. Hardware-level tests should confirm sysfs output attributes reflect real port configuration, TSCU resync works on capable devices, and CTS-triggered MSC window switching completes without timeout logs.
