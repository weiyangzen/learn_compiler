# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dmub_abm_lcd.h

## Purpose
- Declares LCD-specific DMUB ABM helper functions used by the generic DMUB ABM wrapper.
- Separates per-panel LCD command details from the object creation and feature-filtering logic in `dmub_abm.c`.

## Important APIs/Data Structures
- Declares initialization, level, current/target backlight, config, pause, save/restore, pipe, PWM backlight, and event-setting functions.
- Uses `struct abm` as the generic ABM object and `struct abm_save_restore` as the firmware state exchange payload.
- Parameters expose panel instance, panel mask, OTG instance, power-sequencer instance, stream instance, frame ramp, and scaling event data.

## Control Flow
- This header has no runtime execution.
- Callers invoke these helpers after determining that an ABM operation applies to an LCD/eDP panel.

## Dependencies
- Includes `dce_abm.h` for the ABM object and register metadata types.
- Depends on DMUB command and DC context types through the implementation file and included ABM headers.

## Integration Points
- Consumed by `dmub_abm.c` as the implementation surface for LCD ABM behavior.
- The declarations mirror firmware ABM command types, making this header the local C interface to those command paths.

## Risks
- Signature changes must be synchronized with both wrapper callbacks and firmware-command payload builders.
- Panel instance and mask arguments are easy to confuse; incorrect use can affect multi-eDP behavior.

## Test/Build Signals
- Compile success verifies all wrapper calls in `dmub_abm.c` still match the LCD helper signatures.
- Runtime validation comes from the ABM command paths declared here: level, config, pause, save/restore, pipe, PWM, and event handling.
