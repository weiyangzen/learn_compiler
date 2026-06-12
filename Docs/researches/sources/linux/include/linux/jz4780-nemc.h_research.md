# Research: sources/linux/include/linux/jz4780-nemc.h

## Purpose
`jz4780-nemc.h` declares the interface for the Ingenic JZ4780 NAND/external memory controller, especially bank typing and assertion control.

## Important APIs and Data Structures
The header defines `JZ4780_NEMC_NUM_BANKS` as 7 because hardware banks are numbered from 1. `enum jz4780_nemc_bank_type` distinguishes SRAM and NAND banks. Public functions are `jz4780_nemc_num_banks()`, `jz4780_nemc_set_type()`, and `jz4780_nemc_assert()`.

## Control Flow
Consumers query supported bank count, set a bank's connected device type, and assert or deassert a bank through the controller implementation. The header itself only declares the control surface.

## Dependencies
It depends on `linux/types.h` and forward-declares `struct device`.

## Integration Points
NAND, SRAM, and board/platform drivers use these helpers to coordinate bank configuration with the NEMC parent device.

## Risks
The bank numbering convention is non-zero-based; treating `JZ4780_NEMC_NUM_BANKS` as six zero-based banks could address the wrong bank. The declarations do not express locking or lifetime, so callers must follow the parent driver's device model constraints.

## Test/Build Signals
Build signals come from JZ4780 NEMC consumers. Runtime signals include correct bank count reporting, successful NAND/SRAM probing, and valid assert/deassert sequencing on supported boards.
