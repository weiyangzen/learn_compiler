# Research: sources/linux/include/linux/mtd/ndfc.h

## Purpose
Defines register offsets, control bits, and platform settings for the IBM/AMCC NDFC NAND flash controller.

## Important APIs/data structures
Macros name NDFC command, ALE, data, ECC, bank config, control, status, hardware-control, and revision registers. Bitfields cover ready status, control reset/interrupt/autoread/bank/address-cycle modes, bank enable/CE style/bus width, and maximum bank count. `struct ndfc_controller_settings` carries controller clock and bank settings; `struct ndfc_chip_settings` carries bank select, chip offset, and BCFG value.

Local declaration scan: 36 macros, 2 struct declarations, 0 enum declarations. Notable declarations include structs `ndfc_controller_settings`, `ndfc_chip_settings`.

## Control flow
The controller driver programs bank configuration, selects a bank with `NDFC_CCR_BS()`, issues command/address/data cycles through mapped registers, checks ready status, and uses hardware-control bits for reset/ECC/autoread behavior.

## Dependencies
Includes `linux/platform_device.h` for platform integration. Direct include scan: none.

## Integration points
Used by platform code and the NDFC NAND controller driver to bind board-specific bank layout to raw NAND registration.

## Risks
Bank-select and address-cycle fields are hardware-specific; incorrect BCFG/CCR settings can address the wrong chip or use the wrong bus width. Maximum bank assumptions constrain multi-chip layouts.

## Test/build signals
Compile signals are NDFC controller builds. Runtime signals include correct bank enablement, chip ID reads from all configured banks, ready/status behavior, and raw NAND erase/program/read tests.
