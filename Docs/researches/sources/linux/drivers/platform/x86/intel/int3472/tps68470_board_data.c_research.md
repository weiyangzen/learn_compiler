# Research: sources/linux/drivers/platform/x86/intel/int3472/tps68470_board_data.c

## Purpose
This file provides DMI-selected board data for Windows-style INT3472 TPS68470 camera PMIC platforms.

## Important APIs/Data Structures
It defines regulator consumer supplies and `tps68470_regulator_platform_data` for Surface Go, Dell Latitude 7212, and MSI Prestige 14 AI+ Evo C2VMG camera sensors. It also defines GPIO lookup tables for specific sensors and an optional software node enabling GPIO daisy-chain behavior on MSI hardware.

## Control Flow
`int3472_tps68470_get_board_data()` iterates DMI matches, retrieves the candidate board-data pointer, and returns it only when the TPS68470 I2C `dev_name` matches the probed device. Otherwise it returns NULL.

## Dependencies
The file depends on DMI, GPIO machine lookup tables, regulator machine constraints, software-node properties, TPS68470 regulator platform data, and the private TPS68470 board-data header.

## Integration Points
`tps68470.c` consumes the returned board data to add lookup tables and pass regulator/GPIO platform data to MFD child devices. The consumer supply names map PMIC rails to camera sensor I2C device names.

## Risks
Board data is highly specific: wrong DMI or device-name matching can apply incorrect voltages or GPIO mappings. Multiple boards can share the same TPS68470 device name, so DMI is required before the device-name check. Regulator constraints encode real hardware voltage expectations.

## Test/Build Signals
Runtime signals include matching board data on supported Surface, Dell, and MSI systems and camera sensors obtaining expected supplies/GPIOs. Unsupported systems should fail cleanly with no board data rather than guessing.
