# Research: sources/linux/drivers/video/fbdev/via/chip.h

## Purpose
`chip.h` centralizes VIA graphics chip identifiers, PCI IDs, transmitter identifiers, I2C addresses, data-width flags, 2D engine generation tags, and data structures describing chip, TMDS, LVDS, and output-drive settings.

## Important APIs/data structures
The header defines chip constants from `UNICHROME_CLE266` through `UNICHROME_VX900`, corresponding device IDs, revision IDs for CLE266 and CX700, TMDS/LVDS transmitter constants, I2C target addresses, and digital transmitter data mode flags.

Important structures include `struct tmds_chip_information`, `struct lvds_chip_information`, `enum via_2d_engine`, `struct chip_information`, `struct tmds_setting_information`, `struct lvds_setting_information`, `struct GFX_DPA_SETTING`, and `struct VT1636_DPA_SETTING`.

## Control flow
This header has no executable control flow. `hw.c`, `dvi.c`, `lcd.c`, and `accel.c` consume its constants to identify hardware, choose 2D engine behavior, route outputs, select I2C ports, and program digital pad/drive settings.

## Dependencies
It includes `global.h`, which in turn includes many VIA and kernel headers. The structures reference common driver constants such as interfaces, IGA paths, panel modes, and device states from other VIA headers.

## Integration points
`struct chip_information` is embedded in the VIA driver's shared state and acts as the central hardware description for acceleration, DVI, LVDS, and mode programming. The output setting structures are passed across DVI/LCD/hardware files when initializing transmitters and setting modes.

## Risks
The header includes `global.h` while `global.h` includes `chip.h`, relying on include guards to avoid recursion; changes here must be careful about type visibility. Chip and transmitter constants are used in large switch statements, so adding a chip requires updates in multiple implementation files. Typos in transmitter names or I2C addresses would cause probe-time misidentification or failed panel detection.

## Test/build signals
Build signals include clean inclusion from all VIA driver objects and no incomplete-type errors. Runtime signals include correct chip revision detection, correct 2D engine selection, successful TMDS/LVDS identification, and output interface routing for every supported chip constant.
