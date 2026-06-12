# Research: sources/linux/drivers/mtd/nand/raw/bcm47xxnflash/ops_bcm4706.c

## Purpose
This file implements BCM4706-specific NAND access through BCMA ChipCommon NFLASH registers. It uses legacy raw NAND callbacks because the hardware command/address/data layout does not map cleanly to generic `cmd_ctrl` or default command handling.

## Important APIs and Data Structures
The public entry point is `bcm47xxnflash_ops_bcm4706_init()`. Private helpers include `bcm47xxnflash_ops_bcm4706_ctl_cmd()` for issuing control words, `bcm47xxnflash_ops_bcm4706_poll()` for ready/error polling, and bulk read/write routines operating in 32-bit chunks through `BCMA_CC_NFLASH_DATA`.

The init function installs legacy callbacks: `select_chip`, `cmd_ctrl`, `dev_ready`, `cmdfunc`, `read_byte`, `read_buf`, `write_buf`, and feature stubs. State fields in `struct bcm47xxnflash` track current command, page, column, and cached READID bytes.

## Control Flow
Initialization installs callbacks, sets `chip_delay`, enables flash BBT use, disables ECC (`NAND_ECC_ENGINE_TYPE_NONE`), enables NAND flash access in ChipCommon, calculates wait counters from package/PLL frequency, writes `BCMA_CC_NFLASH_WAITCNT0`, then runs `nand_scan()`. After scan it validates that chip size is a power of two, computes column/row address byte sizes, and writes `BCMA_CC_NFLASH_CONF`.

Command handling is centralized in `cmdfunc()`. RESET uses `cmd_ctrl` then waits ready. READID issues a special READID control sequence and preloads eight ID bytes. STATUS issues the status command and later `read_byte()` performs a data read. READ0 mostly defers until `read_buf()`. READOOB offsets column into OOB. ERASE1 sends both erase commands in one control sequence. SEQIN programs page/column registers and prepares writes. PAGEPROG sends the program command and polls ready.

Bulk reads set page/column registers, prepare a READSTART sequence for up to 512 bytes, then pull 32-bit words. Bulk writes push 32-bit words and advance the current column.

## Dependencies
The file depends on BCMA ChipCommon register accessors, raw NAND legacy callbacks, Linux delay/logging helpers, and the local private header. It assumes BCM4706 NFLASH register definitions from BCMA headers.

## Integration Points
`main.c` calls the init function for BCM4706 only. The NAND core then enters this file through legacy callbacks. MTD registration is completed by `main.c` after successful scan.

## Risks
ECC is explicitly unimplemented, so data integrity depends on flash characteristics or upper layers. Data paths cast buffers to `u32 *` and transfer in four-byte increments, making alignment and length assumptions important. The polling loop is busy and bounded by `NFLASH_READY_RETRIES`. READID relies on knowing the maximum bytes the NAND core will request. Unsupported commands only log errors and may return zeros.

## Test and Build Signals
Build requires BCMA and raw NAND support. Runtime signals include successful wait-counter setup, `nand_scan()` success, valid power-of-two flash size, correct `BCMA_CC_NFLASH_CONF`, and absence of control-command timeout or polling-error logs during erase/read/program operations.
