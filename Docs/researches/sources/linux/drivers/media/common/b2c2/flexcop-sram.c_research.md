# Research: sources/linux/drivers/media/common/b2c2/flexcop-sram.c

## Purpose
This file provides the active SRAM and WAN routing controls for FlexCop chips. It configures SRAM chip sizing by revision, routes functional SRAM clients to destination targets, toggles SRAM DMA control bits, and sets WAN speed.

## Important APIs/Data Structures
- `flexcop_sram_init()` selects the expected SRAM chip layout for FlexCopII/IIB or FlexCopIII.
- `flexcop_sram_set_dest()` maps NET, CAI, CAO, and MEDIA SRAM clients to a target.
- `flexcop_wan_set_speed()` writes `wan_speed_sig`.
- `flexcop_sram_ctrl()` updates USB/WAN, SRAM DMA, and maximum-fill control bits.
- The disabled `#if 0` block contains historical SRAM read/write/detect routines and is not built.

## Control Flow
Initialization switches on `fc->rev`: FlexCopII and FlexCopIIb use `FC_SRAM_1_32KB`, FlexCopIII uses `FC_SRAM_1_48KB`, and unknown revisions return `-EINVAL`. Destination programming reads `sram_dest_reg_714`, validates that FlexCopII/IIB do not target the FlexCopIII CA destination, updates only selected destination fields, writes the register, and delays for 1000 microseconds.

## Dependencies
- Uses `flexcop_set_ibi_value`, `fc->read_ibi_reg()`, and `fc->write_ibi_reg()`.
- Requires revision and SRAM enums from `flexcop-reg.h`.
- Uses `udelay()` after destination writes.

## Integration Points
`flexcop_device_initialize()` invokes `flexcop_sram_init()` after revision detection. Exported SRAM helpers are available to bus-specific or frontend-related code that needs to route data paths.

## Risks
- Destination changes are partially masked by the `dest` bitmask, so callers must pass the intended client bits explicitly.
- FlexCopIII-only CA routing is rejected for older chips, but other invalid combinations are not deeply validated.
- The 1000 microsecond delay is marked as questionable, so timing-sensitive hardware behavior may be poorly characterized.
- The large disabled detection block references obsolete symbols and should not be assumed buildable.

## Test/Build Signals
- Build signal: only the active top portion is compiled; the disabled detector code should not affect builds.
- Runtime signal: initialization should return success for known chip revisions and write `wan_ctrl_reg_71c.sram_chip`.
- Functional signal: DMA/USB routing tests should verify the intended SRAM destination fields change without disturbing unrelated destinations.
