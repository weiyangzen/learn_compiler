# Research: sources/linux/drivers/media/i2c/et8ek8/et8ek8_mode.c

## Purpose
This file is a static mode-table provider for the ET8EK8/Stingray image sensor. It does not implement I2C or V4L2 operations directly; instead it defines sensor register lists and an exported `meta_reglist` table consumed by the rest of the ET8EK8 driver.

## Important APIs and Data Structures
- `struct et8ek8_reglist` combines a reglist type, a fully described `struct et8ek8_mode`, and a terminated array of `struct et8ek8_reg` writes.
- `struct et8ek8_meta_reglist meta_reglist` is the externally visible integration object. Its version string is `V14 03-June-2008`, and its `reglist` array ends with a NULL pointer sentinel.
- The static mode lists cover power-on and selectable sensor modes: full 2592x1968 modes, 1296x984 modes, 864x656, and 648x492, with frame intervals from about 3.99 fps to 29.99 fps.
- Register entries use `ET8EK8_REG_8BIT` and terminate with `ET8EK8_REG_TERM`; this file does not use delay or 16-bit data entries even though the shared header supports them.

## Control Flow
There is no executable control flow in this file beyond static initialization. Runtime code is expected to iterate `meta_reglist.reglist[]`, select entries by `.type` and/or `.mode`, then walk each `regs` array until `ET8EK8_REG_TERM`.

The first entry is a `ET8EK8_REGLIST_POWERON` sequence that configures the sensor for a full-resolution 12.07 fps baseline. Later entries are `ET8EK8_REGLIST_MODE` sequences that alter PLL/divider, timing, CCP/LVDS, and DPCM settings for alternate formats and frame rates.

## Dependencies
- Includes only `et8ek8_reg.h`.
- Depends on media bus format constants through the header, notably `MEDIA_BUS_FMT_SGRBG10_1X10` and `MEDIA_BUS_FMT_SGRBG10_DPCM8_1X8`.
- The register semantics are encoded as literal address/value lists; there is no dependency on a parser or generated table in this file.

## Integration Points
- `meta_reglist` is the key integration surface for the ET8EK8 driver.
- The `.type` values distinguish the power-on list from mode lists.
- Each `struct et8ek8_mode` supplies pixel clock, frame interval, exposure limit, bus format, sensitivity, and active/scaled image geometry to the driver side that enumerates formats and programs the sensor.

## Risks
- The file is table-heavy and hardware-specific, so incorrect register values are hard to validate without sensor hardware.
- The `timeperframe` values encode rates as fractions such as `100/1207`; consumers must interpret these exactly rather than assume integer fps.
- Some mode comments and field values differ slightly, such as a `13.12fps` comment paired with denominator `1292`, so documentation and code can drift.
- The list sentinel is a NULL pointer in `meta_reglist`, while individual register arrays use `ET8EK8_REG_TERM`; both termination conventions must be honored.

## Test and Build Signals
- Compile coverage comes from building the ET8EK8 driver object that links this table.
- A useful static check is confirming every `regs` array has an `ET8EK8_REG_TERM` terminator and `meta_reglist.reglist` has a NULL sentinel.
- Runtime validation requires probing the ET8EK8 sensor and switching through all advertised modes while checking frame interval, bus code, and exposure limit behavior.
