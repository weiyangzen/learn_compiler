# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/reg.h

## Purpose
`reg.h` is the RTL8723AE register and bit-definition map. It gives the rest of the driver symbolic names for system, EFUSE, GPIO, LED, firmware mailbox, DMA, PCIe, queue, MAC, beacon, RX/TX, security CAM, WoWLAN, interrupt, rate, and media-status registers and fields.

## Important APIs and Data Structures
- Register offset macros cover low-level blocks such as `REG_SYS_FUNC_EN`, `REG_EFUSE_CTRL`, `REG_MCUFWDL`, `REG_CR`, `REG_LLT_INIT`, `REG_RQPN`, PCIe descriptor base registers, queue controls, EDCA/beacon registers, RCR/TCR, MACID/BSSID, CAM registers, and security config.
- Alias macros map legacy names (`MSR`, `ISR`, `TSFR`, `MACIDR0`) onto RTL8723E register offsets.
- Bit/value macros define media status (`MSR_*`), rate masks (`RATR_*`, `RATE_*`, `RATE_ALL_*`), bandwidth operation bits, CAM algorithms, interrupt masks (`IMR_*`, `PHIMR_*`), and EFUSE/EEPROM control bits.

## Control Flow
This header has no executable flow. It controls behavior indirectly by defining every register constant consumed by `hw.c`, `phy.c`, `rf.c`, `led.c`, `trx.c`, and `sw.c`.

## Dependencies
- Uses kernel `BIT()` macro through include context.
- Depends on chip documentation for offset and bit correctness.

## Integration Points
- `hw.c` uses this file for init, LLT, interrupt, beacon/media, RCR/TCR, EFUSE, security, and power registers.
- `phy.c` and `rf.c` use AFE/RF/MAC/BB-related register names.
- `led.c` uses LED and pinmux register definitions.
- `trx.c` uses queue polling and descriptor-related registers.
- `sw.c` maps register and bit constants into `rtl_hal_cfg.maps`.

## Risks
- Wrong constants affect hardware directly and can be very hard to diagnose.
- Some aliases and unused-register placeholders preserve compatibility with shared rtlwifi code; removing them may break indirect map users.
- The file mixes register offsets, bit masks, rates, and security values; name collisions or accidental reuse are possible during maintenance.

## Test and Build Signals
- Compile verifies macro availability, not correctness.
- Real validation requires hardware init, TX/RX, interrupts, CAM security, LED, beacon, power management, and rate-control behavior.
