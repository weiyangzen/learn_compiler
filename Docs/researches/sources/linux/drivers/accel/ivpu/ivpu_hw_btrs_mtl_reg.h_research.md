# Research: sources/linux/drivers/accel/ivpu/ivpu_hw_btrs_mtl_reg.h

## Purpose
Defines the Meteor Lake-style buttress register map used for interrupt handling, workpoint programming, PLL state, D0i3, telemetry, and ATS/UFI diagnostics.

## Important APIs/Data Structures
- Interrupt registers: `INTERRUPT_TYPE`, `INTERRUPT_STAT`, local/global masks, and error bits.
- Workpoint request payloads and command registers, plus current PLL and enable state.
- Fuse and tile information: `FMIN_FUSE`, `FMAX_FUSE`, and `TILE_FUSE`.
- Ready/idle state register `VPU_STATUS`.
- Low-power and reset control: `VPU_D0I3_CONTROL` and `VPU_IP_RESET`.
- Telemetry registers and ATS/UFI error log/clear registers.

## Control Flow
Low-level code uses this declarative map to:
1. Program workpoint payload registers and poll command completion.
2. Observe PLL lock and ready/idle state.
3. Enter/exit D0i3 and reset the IP.
4. Decode and clear ATS/UFI errors from buttress interrupts.
5. Read telemetry information for firmware boot params.

## Dependencies
- Includes `<linux/bits.h>`.
- Consumed by `ivpu_hw_btrs.c`.

## Integration Points
- Selected by `ivpu_hw_btrs_gen(vdev) == IVPU_HW_BTRS_MTL`.
- Error and telemetry fields are interpreted by common buttress control code and exposed upward through `ivpu_hw.h`.

## Risks
- MTL has a known interrupt-clear quirk handled elsewhere, so these definitions must stay aligned with that workaround.
- The workpoint and PLL fields directly control power/frequency state, making misuse high impact.

## Test/Build Signals
- Build signal is successful compilation of MTL buttress paths.
- Runtime signals are correct workpoint control, telemetry reporting, and meaningful UFI/ATS error handling on Meteor Lake-class devices.
