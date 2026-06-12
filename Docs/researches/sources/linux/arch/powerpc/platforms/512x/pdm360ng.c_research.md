# Research: sources/linux/arch/powerpc/platforms/512x/pdm360ng.c

## Purpose
This is the PDM360NG board file. It reuses shared MPC512x bring-up and adds a board-specific touchscreen hookup for ADS7846 via GPIO-backed pen IRQ handling.

## Important APIs/Data Structures
The notable structure is `ads7846_platform_data pdm360ng_ads7846_pdata`, populated with a custom `get_pendown_state` callback and low-trigger IRQ flags. Board selection is through `define_machine(pdm360ng)`.

## Control Flow
`pdm360ng_probe()` performs only generic early init. `pdm360ng_init()` runs normal shared init and then optional touchscreen setup. If ADS7846 support is built, `pdm360ng_penirq_init()` finds and maps the GPIO block, clears status, configures direction/enable bits, and `pdm360ng_touchscreen_init()` registers a bus notifier so the matching SPI device receives board-specific platform data when added.

## Dependencies
Depends on shared 512x init, OF lookup, GPIO register access, optional ADS7846 and SPI subsystems, and notifier support.

## Integration Points
Integrates with the SPI bus notifier path rather than explicit platform-device creation. The GPIO register block is discovered from `fsl,mpc5121-gpio`.

## Risks
The touchscreen path is conditional and depends on a late SPI device-add notification. GPIO magic offsets are board-specific and lightly abstracted. If GPIO mapping fails, the board still boots but touchscreen support is absent.

## Test/Build Signals
Build signals are the conditional compilation around `CONFIG_TOUCHSCREEN_ADS7846`. Runtime signals include error logs for missing GPIO mapping and successful platform-data injection for `ti,ads7846` devices.
