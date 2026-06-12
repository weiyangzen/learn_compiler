# Research: sources/linux/include/linux/pata_arasan_cf_data.h

## Purpose
Defines platform data for the Arasan CompactFlash PATA host controller.

## Important APIs/Data Structures
`struct arasan_cf_pdata` contains `cf_if_clk`, selecting one of the `CF_IF_CLK_*` encoded clock rates, and `quirk`, holding controller capability quirks such as `CF_BROKEN_PIO`, `CF_BROKEN_MWDMA`, and `CF_BROKEN_UDMA`. `set_arasan_cf_pdata()` stores the platform data pointer in `pdev->dev.platform_data`.

## Control Flow
The only inline helper directly assigns platform data to a platform device. Driver probe code later reads the stored data to configure clocking and disable broken modes.

## Dependencies
Includes `linux/platform_device.h` for `struct platform_device`.

## Integration Points
Board/platform setup code supplies this structure to the PATA Arasan CF driver, allowing hardware-specific clock and quirk description outside the driver core.

## Risks
The platform data pointer must outlive device probe. Incorrect quirk bits may enable unsupported transfer modes or unnecessarily degrade performance.

## Test/Build Signals
Build signals include platform users compiling against the clock and quirk macros. Runtime validation should confirm selected CF interface clock and transfer-mode masking on affected hardware.
