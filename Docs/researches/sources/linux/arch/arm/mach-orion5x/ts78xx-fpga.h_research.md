# Research: sources/linux/arch/arm/mach-orion5x/ts78xx-fpga.h

## Purpose
Header describing TS-78xx FPGA identification values and the tiny data model used to represent optional FPGA-backed devices.

## Important APIs/Data Structures
Notable structs/types: `fpga_device`, `fpga_devices`, `ts78xx_fpga_data`.
Notable constants/macros: `TS7800_FPGA_MAGIC`, `FPGAID`.

## Control Flow
This header has no direct runtime path. Its control impact comes from the declarations and constants it exports to sibling C/assembly files, so drift between this contract and its consumers would surface at compile time or as low-level hardware misconfiguration.

## Dependencies
Few explicit include dependencies; the file is mostly standalone declarations/data.

## Integration Points
Consumers are sibling machine files that include this header for constants, prototypes, or exported static-data declarations.

## Risks
No special algorithmic risk stands out, but this machine-layer code still has high blast radius because it runs during boot and hardware bring-up.

## Test/Build Signals
## Test/build signals
compile validation mainly comes from inclusion by sibling sources rather than dedicated tests.
