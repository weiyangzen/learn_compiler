# Research: sources/linux/drivers/phy/microchip/lan966x_serdes_regs.h

## Purpose
`lan966x_serdes_regs.h` defines LAN966X HSIO register address macros and bitfield helpers used by `lan966x_serdes.c`. It covers 6G SerDes lane configuration/status, MPLL configuration, hardware mux configuration, RGMII configuration, and DLL delay configuration.

## Important APIs and Data Structures
- `enum lan966x_target` assigns `TARGET_HSIO = 32` and `NUM_TARGETS = 66`.
- `__REG(...)` packages register addressing tuple arguments consumed by the driver's `lan_offset()` macro.
- Register tuple macros include `HSIO_SD_CFG(g)`, `HSIO_MPLL_CFG(g)`, `HSIO_SD_STAT(g)`, `HSIO_HW_CFG`, `HSIO_RGMII_CFG(r)`, and `HSIO_DLL_CFG(r)`.
- Each field has `*_SET(x)` and `*_GET(x)` helpers based on `FIELD_PREP()` and `FIELD_GET()` or explicit shift/mask expressions.
- Major field groups include SerDes reset/rate/inversion/enable bits, MPLL multiplier and reference controls, status lock/state bits, mux enable/config fields, RGMII TX clock/reset fields, and DLL enable/delay bits.

## Control Flow
- This header has no runtime control flow by itself. It supplies register layout metadata to the C driver.
- `lan966x_serdes.c` passes the register tuple macros into `lan_offset()` to compute MMIO offsets, then uses field macros for masked read-modify-write operations.
- Status `*_GET()` helpers decode values read after lane bring-up.

## Dependencies
- The header includes Linux bitfield, type, and warning/bug support headers.
- It is directly included by `lan966x_serdes.c`.
- Its tuple format assumes a companion offset macro compatible with the `__REG()` argument ordering.

## Integration Points
- `HSIO_HW_CFG` fields integrate the mux table in `lan966x_serdes.c` with hardware routing.
- `HSIO_SD_CFG`, `HSIO_MPLL_CFG`, and `HSIO_SD_STAT` support the 6G SerDes setup and status checks.
- `HSIO_RGMII_CFG` and `HSIO_DLL_CFG` support RGMII speed and delay programming.

## Risks
- Incorrect bit masks or tuple dimensions would misprogram hardware even if the C driver logic is correct.
- Some setters use explicit shifts instead of `FIELD_PREP()`, so changes to masks must keep shift constants synchronized.
- `__REG()` intentionally expands to raw arguments; misuse outside the expected offset macro can be hard to read or validate.
- Header guards end with a different comment name than the guard macro, which is cosmetic but can confuse audits.

## Test and Build Signals
- Compile validation occurs through `lan966x_serdes.c`.
- Useful static checks include ensuring every macro referenced by the driver is defined here and that field masks fit the values written by the driver.
- Runtime validation is indirect: successful muxing, MPLL lock, TX common-mode state, RX PLL lock, TX state, RGMII clocking, and DLL delay behavior.
