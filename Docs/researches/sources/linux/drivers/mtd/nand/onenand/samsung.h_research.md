# Research: sources/linux/drivers/mtd/nand/onenand/samsung.h

## Purpose

`samsung.h` is the private register and bit-definition header for the Samsung S3C/S5PC OneNAND controller driver. It gives `onenand_samsung.c` symbolic offsets for controller registers and status bits used for reset, interrupt/error handling, ECC status, device identification, and timing/control.

## Important APIs/Data Structures

This header exports macros rather than functions or structures. Important register offsets include `MEM_CFG_OFFSET`, `MEM_RESET_OFFSET`, `INT_ERR_STAT_OFFSET`, `INT_ERR_ACK_OFFSET`, `ECC_ERR_STAT_OFFSET`, ID/version offsets, data/boot buffer size offsets, address-width offsets, `TRANS_SPARE_OFFSET`, `INT_PIN_ENABLE_OFFSET`, `ACC_CLOCK_OFFSET`, and `FLASH_AUX_CNTRL_OFFSET`. Important bit definitions include reset commands `ONENAND_MEM_RESET_*`, interrupt/error status bits such as `RST_CMP`, `BLK_RW_CMP`, `ERS_CMP`, `PGM_CMP`, `LOAD_CMP`, `LOCKED_BLK`, `ERS_FAIL`, `PGM_FAIL`, `INT_TO`, and `LD_FAIL_ECC_ERR`, plus `TSRF` for spare transfer mode.

## Control Flow

The header has no executable control flow. It controls driver behavior indirectly by naming the registers and bit masks that `onenand_samsung.c` reads and writes in reset, wait, command, OOB transfer, BBT wait, lock-status, probe, and sync-read reporting paths.

## Dependencies

The header is self-contained apart from normal C preprocessing. It is included by `onenand_samsung.c`, which supplies Linux I/O accessors and OneNAND core definitions.

## Integration Points

The register offsets map directly to the Samsung controller resources mapped by the platform driver. The status bits are used to translate controller completion and error state into generic OneNAND return values, MTD ECC stats, and kernel diagnostics.

## Risks

Incorrect offsets or bit masks would make the Samsung driver acknowledge the wrong interrupt, miss ECC failures, fail reset detection, or program the wrong controller mode. Because these definitions are hardware contracts, changes must be coordinated with the corresponding SoC manuals and the command paths in `onenand_samsung.c`.

## Test/Build Signals

Build signal is successful inclusion by `onenand_samsung.c`. Runtime signals are indirect: reset completion is detected, ID registers read correctly during scan, interrupt/error acknowledgements clear expected bits, ECC error paths trigger only on real errors, and spare-transfer mode reads/writes OOB data correctly.
