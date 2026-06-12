# Research: sources/linux/drivers/staging/rtl8723bs/hal/sdio_halinit.c

## Purpose
This file is the SDIO-specific hardware initialization, deinitialization, adapter-info, interface-configuration, and SDIO hardware-variable wrapper for RTL8723BS. It sequences card power-on, firmware loading, PHY/RF setup, TX/RX queue setup, interrupt setup, efuse parsing, calibration, and power-down.

## Important APIs and Data Structures
Public APIs include `_InitPowerOn_8723BS()`, `rtl8723bs_hal_init()`, `rtl8723bs_hal_deinit()`, `rtl8723bs_init_default_value()`, `rtl8723bs_interface_configure()`, `ReadAdapterInfo8723BS()`, `SetHwReg8723BS()`, `GetHwReg8723BS()`, `SetHwRegWithBuf8723B()`, and `GetHalDefVar8723BSDIO()`. Internal helpers configure card enable, queue reserved pages, TX boundaries, TRXDMA queue priority, page sizes, WMAC filters, EDCA, retry, RX aggregation, interrupts, RF type, power-down mode, efuse cell selection, MAC address, board type, and PROM content. The main state lives in `struct adapter`, `struct hal_com_data`, `struct pwrctrl_priv`, `struct eeprom_priv`, and `struct dvobj_priv`.

## Control Flow
Card enable unlocks power-control registers and runs the SDIO power sequence if MAC power control is off. Full init powers on the chip, disables early mode, downloads firmware, initializes firmware variables, detects power-down mode, sets RF type and channel, runs MAC/BB/RF config, caches RF channel registers, configures TX page allocation and LLT, sets DMA boundaries, page size, driver-info size, MAC address, network type, receive filters, adaptive control, EDCA, retry, RX aggregation, operation mode, beacon parameters, interrupts, burst length, CAM, initial channel/bandwidth, antenna selection, BAR and HW sequence registers, SDIO TX/RX control, ODM/DM, TX free-page status, MAC TX/RX enable, NAV upper bound, management ACK reporting, LC/IQ calibration, power tracking, and BT coexistence hardware config. Deinit either enters IPS firmware power save or runs the card-disable sequence.

## Dependencies
The file depends on `drv_types.h`, `rtl8723b_hal.h`, `hal_com_h2c.h`, power sequence parsing from `HalPwrSeqCmd.h`, common register constants, SDIO local register constants, firmware/PHY/RF functions from the listed HAL C files, BT coexistence APIs, efuse parsing helpers, and interrupt/status functions in `sdio_ops.c`.

## Integration Points
This file is the central bring-up caller for `rtl8723b_hal_init.c`, `rtl8723b_phycfg.c`, `rtl8723b_rf6052.c`, and `sdio_ops.c`. It configures `dvobj_priv` TX pipe mapping for `rtl8723bs_xmit.c`, sets receive parameters consumed by `rtl8723bs_recv.c`, and wraps common hardware-variable handlers by handling SDIO-specific RPWM, CPWM, firmware power-state, C2H buffer handling, and LPS DM cases first.

## Risks
Initialization ordering is critical and hardware-specific. Power-on before CMD53, firmware readiness before H2C, PHY register setup before RF access, queue boundaries before LLT, and interrupts after masks are all required. Deinit has different paths for IPS and normal shutdown. Efuse reading may power the card temporarily and then disable it if hardware init has not completed. Calibration waits on firmware/BT coordination and can delay init. `rtl8723bs_interface_configure()` calls `Hal_MappingOutPipe()` twice in this snapshot, which may be intentional redundancy or review debt.

## Test and Build Signals
Build signals include all init helpers and register constants resolving. Runtime signals include successful `rtl8723bs_hal_init()` return, `bFWReady` true, RF power state `rf_on`, populated free-page/OQT counters, enabled interrupts, valid MAC from efuse or random fallback, successful channel setup, LC/IQ calibration completion, and clean card disable during unload or IPS entry.
