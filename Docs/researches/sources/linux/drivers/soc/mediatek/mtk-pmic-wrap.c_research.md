# Research: sources/linux/drivers/soc/mediatek/mtk-pmic-wrap.c

## Purpose
This file implements the MediaTek PMIC wrapper bus driver. It initializes the SoC-side wrapper, communicates with supported PMIC slave devices, exposes a regmap to child devices, handles wrapper interrupts, and populates PMIC subdevices.

## Important APIs/Data Structures
`struct pmic_wrapper` is per-device state. `struct pmic_wrapper_type` describes the SoC master register map, type, interrupt masks, arbiter settings, capabilities, and init callbacks. `struct pwrap_slv_type` describes PMIC slave DeW registers, PMIC type, optional companion PMIC, regmap ops, and slave capabilities. `pwrap_regops16` and `pwrap_regops32` select 16-bit or 32-bit PMIC access methods.

## Control Flow
Probe matches the PMIC child node, allocates wrapper state, maps `pwrap` and optional bridge resources, gets resets and clocks, optionally initializes the wrapper if the bootloader did not, validates init-done state, programs watchdog/timer/interrupt registers, requests the IRQ, creates a regmap, and populates child devices. Initialization resets the wrapper/slave, enables WACS channels, configures register timing, optional serial delay, dual I/O, security/cipher/CRC, SoC-specific settings, and init-done registers.

## Dependencies
The driver depends on platform resources, named MMIO resources, reset controllers, clocks, interrupts, regmap, OF child matching, and supported PMIC compatible strings. Kconfig requires `RESET_CONTROLLER` and `OF` and selects `REGMAP`.

## Integration Points
It binds many SoC wrapper compatibles from MT2701 through MT8516 and PMIC child compatibles such as MT6323, MT635x, MT6380, and MT6397. The resulting regmap is used by PMIC child drivers populated from the wrapper node.

## Risks
Initialization is hardware-sequence sensitive; timeout failures can leave the PMIC bus unusable. Some master data contains comments such as `NEED CONFIRM` for MT8195 interrupt/arbiter values. Companion PMIC handling and cipher readiness add extra failure paths. A bootloader-initialized wrapper skips much of `pwrap_init()`, so probe must tolerate inherited state.

## Test/Build Signals
Build with `CONFIG_MTK_PMIC_WRAP`. Runtime signals include successful PMIC child match, wrapper init-done bit set, no WACS timeout, regmap creation, IRQ registration, and successful population of PMIC child devices.
