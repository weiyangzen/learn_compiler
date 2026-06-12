# Research: sources/linux/drivers/reset/reset-tn48m.c

## Purpose
Provides reset control for the Delta TN48M CPLD using a parent regmap.

## Important APIs/Data Structures
`tn48m_resets[]` maps binding reset IDs to bit numbers in `TN48M_RESET_REG`. `struct tn48_reset_data` embeds `reset_controller_dev` and stores the parent regmap.

## Control Flow
Probe fetches the parent regmap, allocates private state, and registers reset ops. The `.reset` operation clears the target bit, then polls the register until the bit returns high or times out. Status reads the register and reports asserted when the bit is low.

## Dependencies
Depends on platform devices, parent regmap, reset-controller core, poll helpers through regmap, and `delta,tn48m-reset.h` binding IDs.

## Integration Points
Compatible string is `delta,tn48m-reset`. It is intended as an MFD/CPLD child using its parent register map.

## Risks
No separate assert/deassert operations are provided. Reset completion depends on hardware self-restoring the bit within 125 ms. Regmap update errors from the initial clear are ignored before polling.

## Test/Build Signals
Build requires the Delta binding header and regmap polling support. Runtime signals are parent regmap availability and successful poll completion for each reset line.
