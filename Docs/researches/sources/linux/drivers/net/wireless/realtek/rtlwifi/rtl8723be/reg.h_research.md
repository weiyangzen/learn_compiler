# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723be/reg.h

## Purpose
This header is the RTL8723BE register and bit-definition map. It gives the rest of the driver symbolic names for MAC, DMA, PCIe, interrupt, EDCA, beacon, security, EFUSE, USB/SIE, rate, and default EEPROM constants.

## Important APIs/Data Structures
- Register address macros such as `REG_SYS_FUNC_EN`, `REG_MCUFWDL`, `REG_PCIE_CTRL_REG`, `REG_RCR`, `REG_CAMCMD`, and `REG_SECCFG`.
- Alias macros such as `MSR`, `ISR`, `TSFR`, `MACIDR0`, and `PBP` bridge older rtlwifi naming to RTL8723BE offsets.
- Interrupt bit macros include `IMR_*` for host interrupts and `HSIMR_*`/`HSISR_*` for host-system GPIO/power interrupts.
- Rate masks include `RRSR_*`, `RATR_*`, `RATE_*`, and aggregate sets such as `RATE_ALL_CCK` and `RATE_ALL_OFDM_1SS`.
- Security/CAM constants define CAM modes, valid bits, command bits, and security register flags.
- EFUSE/EEPROM sizing and defaults include `HWSET_MAX_SIZE`, `EFUSE_REAL_CONTENT_LEN`, `EEPROM_DEFAULT_THERMALMETER`, and related calibration defaults.

## Control Flow
The file has no executable control flow. Its constants are consumed by initialization, interrupt recognition, descriptor handling, EFUSE parsing, firmware download, security setup, power management, and PHY/RF programming code. Callers perform reads and writes through rtlwifi I/O helpers using these offsets and masks.

## Dependencies
- Relies on `BIT()` from Linux kernel headers through including translation units.
- Consumers must pair these constants with the correct access width; the header itself does not encode byte/word/dword width.
- Several constants are mapped into `struct rtl_hal_cfg.maps` in `rtl8723be/sw.c`.

## Integration Points
- `rtl8723be/sw.c` maps many register and bit constants into generic rtlwifi indices.
- `rtl8723be/trx.c` writes `REG_PCIE_CTRL_REG` for TX polling and uses rate/security constants through included headers.
- `rtl8723com/fw_common.c` carries duplicate common firmware register constants for shared 8723 logic, so edits require coordination.
- Power sequencing in `pwrseq.h` mirrors some offsets literally instead of using these names.

## Risks
- Wrong offsets or bit definitions can corrupt hardware state across unrelated subsystems.
- Duplicated common register definitions between this file and `rtl8723com/fw_common.h` can drift.
- Register width assumptions are implicit, so a correct offset used with the wrong accessor can still fail.
- Some comments note uncertainty, such as a commented `RTL_IMR_BCNDOK8` mapping in `sw.c`, which signals historical hardware-definition ambiguity.

## Test/Build Signals
- Build signal: all users must compile with the expected macro names.
- Runtime signal: interrupts are recognized, EFUSE reads succeed, CAM security entries program correctly, and firmware/download registers behave as expected.
- Hardware regression signal: wrong values usually surface as missing interrupts, failed association, broken encryption, failed firmware boot, or TX/RX DMA stalls.
