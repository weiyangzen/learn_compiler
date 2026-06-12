# Research: sources/linux/include/linux/mfd/stpmic1.h

## Purpose
This header defines STPMIC1 PMIC registers, interrupt status bits, regulator control offsets, and shared device data.

## Important APIs and Data Structures
The dominant symbol family is `INT_CLEAR` across 212 lines. Representative macros/constants: `TURN_ON_SR`, `TURN_OFF_SR`, `ICC_LDO_TURN_OFF_SR`, `ICC_BUCK_TURN_OFF_SR`, `RREQ_STATE_SR`, `VERSION_SR`, `MAIN_CR`, `PADS_PULL_CR`, `BUCKS_PD_CR`, `LDO14_PD_CR`, `LDO56_VREF_PD_CR`, `VBUS_DET_VIN_CR`, `PKEY_TURNOFF_CR`, `BUCKS_MASK_RANK_CR`, `BUCKS_MASK_RESET_CR`, `LDOS_MASK_RANK_CR`, and 125 more. Enums and enum-style groups: none declared in this header. Defined structs: `stpmic1`.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
The header has no direct include dependencies and relies on consumers or forward declarations for surrounding kernel types. It references kernel-facing types such as `device`, `regmap`, `regmap_irq_chip_data`.

## Integration Points
Integration points include the MFD parent probe, regmap configuration, regulator descriptors, IRQ masking/status handling, power-management hooks, and board/firmware data that names supplies and child devices.

## Risks
The header exposes a large hardware contract; off-by-one enum use, wrong variant tables, or stale register offsets can silently target the wrong hardware field. Interrupt status and mask bits must be kept aligned; acknowledging or masking the wrong bit can lose wake, fault, alarm, or power-button events. Voltage selector masks and ramp-delay constants are safety-sensitive because incorrect values can over/under-voltage rails or break suspend sequencing.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; IRQ-domain or regmap-IRQ tables deliver the expected named events; regulator descriptors produce correct voltage counts, enable masks, and suspend/ramp behavior.
