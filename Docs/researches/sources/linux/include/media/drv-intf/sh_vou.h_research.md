# Research: sources/linux/include/media/drv-intf/sh_vou.h

## Purpose
This header defines platform data for the SuperH Video Output Unit driver, including output bus format, I2C adapter, attached board information, and sync/clock polarity flags.

## Important APIs/Data Structures
- `SH_VOU_PCLK_FALLING`, `SH_VOU_HSYNC_LOW`, and `SH_VOU_VSYNC_LOW` encode bus polarity flags.
- `enum sh_vou_bus_fmt` selects 8-bit, 16-bit, or BT.656 output bus mode.
- `struct sh_vou_pdata` contains bus format, I2C adapter ID, I2C board info pointer, and flags.

## Control Flow
Platform code passes `sh_vou_pdata` to the VOU driver. Probe and setup code use it to instantiate the output encoder over I2C and program the bus format and signal polarities before display output.

## Dependencies
The header includes `<linux/i2c.h>` for `struct i2c_board_info`.

## Integration Points
It connects legacy SuperH board descriptions with the SH VOU media/display driver and any I2C-controlled output component.

## Risks
The `board_info` pointer must remain valid for the driver’s initialization path. Incorrect bus format or polarity can produce no video or unstable sync. I2C adapter numbering is platform-specific and fragile across board changes.

## Test/Build Signals
Build validation is compilation of SH VOU platform users. Runtime testing should verify each bus format, polarity flag combinations, I2C encoder registration, and output signal stability.
