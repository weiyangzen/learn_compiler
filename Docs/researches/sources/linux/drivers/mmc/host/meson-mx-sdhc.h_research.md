# Research: sources/linux/drivers/mmc/host/meson-mx-sdhc.h

## Purpose
This header defines the shared register map, bitfields, and clock-registration prototype for the Meson MX SDHC host controller. It is the common contract between the SDHC MMC driver and its clock-controller helper.

## Important APIs/Data Structures
- Register offsets cover command argument/send/control/status, clock control, DMA address/PDMA, misc settings, data, interrupt control/status, software reset, enhanced settings, and clock phase.
- Bitfield macros describe command response/data flags, data bus type, DDR mode, RX/TX endian, FIFO thresholds, interrupt enable/status bits, reset domains, Meson8m2 enhanced controls, and clock phase fields.
- `struct clk_bulk_data` is forward-declared so the header can declare `meson_mx_sdhc_register_clkc()` without including the full clock bulk definition.
- `meson_mx_sdhc_register_clkc()` is the integration API implemented by `meson-mx-sdhc-clkc.c`.

## Control Flow
The header has no executable control flow. It structures the SDHC driver's flow by naming the fields used during reset, clock setup, command launch, DMA setup, IRQ masking/acknowledgement, response reads, FIFO cleanup, and tuning.

## Dependencies
- Linux bitfield helpers for `GENMASK`, `BIT`, `FIELD_PREP`, and `FIELD_GET` users.
- Consumers must include appropriate device, I/O, regmap, clock, and MMC headers in their implementation files.

## Integration Points
- Included by both `meson-mx-sdhc-mmc.c` and `meson-mx-sdhc-clkc.c`.
- Register definitions align the clock helper's mux/divider/gates with the MMC driver's request and IOS handling.
- The interrupt and reset bit definitions are used by the threaded IRQ and hardware initialization paths in the MMC driver.

## Risks
- Several bitfields encode hardware-specific behavior for different Meson generations; changing a mask or shift affects both clock setup and request execution.
- `MESON_SDHC_SEND_TOTAL_PACK` and block-size fields drive MMC host limits, so incorrect widths can allow unsupported request sizes.
- The forward declaration keeps the header light but depends on consumers including the right clock types before using the function.

## Test/Build Signals
- Build failures in the Meson MX SDHC driver or clock helper will catch missing symbols and incompatible macro use.
- Runtime validation is indirect: successful clock registration, command launch, IRQ handling, and tuning all depend on these offsets and masks being correct.
