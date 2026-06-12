# Research: sources/linux/drivers/video/fbdev/via/dvi.h

## Purpose
`dvi.h` declares DVI/TMDS constants and public DVI helper prototypes for the VIA framebuffer driver. It defines VT1632 identification values, DVI panel ID constants, EDID version tags, connector type bits, and the callable DVI operations implemented in `dvi.c`.

## Important APIs/data structures
Key constants include `VT1632_DEVICE_ID_REG`, `VT1632_DEVICE_ID`, DVI size-source flags, DVI panel IDs for common resolutions, `EDID_VERSION_1`, `EDID_VERSION_2`, `DEV_CONNECT_DVI`, and `DEV_CONNECT_HDMI`.

The public function declarations are `viafb_dvi_sense()`, `viafb_dvi_disable()`, `viafb_dvi_enable()`, `viafb_tmds_trasmitter_identify()`, `viafb_init_dvi_size()`, and `viafb_dvi_set_mode()`.

## Control flow
This header has no runtime control flow. It defines the constants that `dvi.c` uses when probing a VT1632 transmitter, interpreting EDID availability, and selecting panel/mode behavior.

## Dependencies
The prototypes depend on `struct tmds_chip_information`, `struct tmds_setting_information`, and `struct fb_var_screeninfo`, which are supplied by the surrounding VIA/global fbdev includes. The header is normally included through `global.h`.

## Integration points
`hw.c` and other VIA driver files use these prototypes to initialize, sense, mode-set, enable, and disable DVI output. The constants form the shared interface between chip identification and DVI register logic.

## Risks
The macro `GET_DVI_SZIE_BY_HW_STRAPPING` contains a spelling error in its name, so any new code must use the existing typo or rename carefully. Panel ID constants are fixed and do not represent a full EDID parser. Function name `viafb_tmds_trasmitter_identify` also preserves a spelling typo, making API cleanup ABI-internal but cross-file invasive.

## Test/build signals
Build signals are successful inclusion from `global.h`, `dvi.c`, and `hw.c`. Runtime behavior is validated indirectly through DVI transmitter detection, connector sense, mode setup, and enable/disable operations.
