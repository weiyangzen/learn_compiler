# Research: sources/linux/drivers/staging/media/atomisp/pci/timed_controller_defs.h

## Purpose
This header defines minimal register layout constants for the AtomISP timed controller block.

## Important APIs/Data Structures
It defines `_HRT_TIMED_CONTROLLER_CMD_REG_IDX` as command register index 0 and `_HRT_TIMED_CONTROLLER_REG_ALIGN` as 4-byte register alignment.

## Control Flow
There is no executable flow. Timed-controller access code uses these constants to address its command register.

## Dependencies
The header has no includes and provides pure hardware constants.

## Integration Points
It integrates with timed-control accessors in the AtomISP/Hive ISP support layer, alongside the timed-controller base address from `system_local.c`.

## Risks
Although small, the constants are hardware ABI. Wrong alignment or command-register index would break timed controller programming.

## Test and Build Signals
Build signals are macro availability to timed-controller code. Runtime signals include timed commands reaching the expected register and no register alignment faults.
