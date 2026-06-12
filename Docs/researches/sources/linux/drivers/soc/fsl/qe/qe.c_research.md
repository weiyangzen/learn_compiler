# Research: sources/linux/drivers/soc/fsl/qe/qe.c

## Purpose
This file provides core QUICC Engine global management: QE reset, command issuing, baud-rate generator setup, clock-source parsing, SNUM allocation, SDMA initialization, firmware upload, firmware information discovery, and optional resume handling.

## Important APIs/Data Structures
Exported APIs include `qe_issue_cmd()`, `qe_get_brg_clk()`, `qe_setbrg()`, `qe_clock_source()`, `qe_get_snum()`, `qe_put_snum()`, `qe_upload_firmware()`, `qe_get_firmware_info()`, `qe_get_num_of_risc()`, and `qe_get_num_of_snums()`. Global `qe_immr` maps the QE internal register block. Static state tracks SNUM tables/bitmap, QE base address, BRG clock, firmware info, and whether firmware has been uploaded.

## Control Flow
`qe_init()` finds an `fsl,qe` node and calls `qe_reset()`. Reset maps the IMMR if needed, initializes SNUMs from device tree or legacy defaults, issues a QE reset command, initializes MURAM, and sets up SDMA buffers. Commands are serialized under `qe_lock` and poll for the command flag to clear. Firmware upload validates magic, version, length, and CRC, optionally configures IRAM split, uploads each microcode blob, programs traps, and stores firmware metadata.

## Dependencies
The file depends on device-tree APIs, big-endian MMIO, polling helpers, CRC32, bitmap APIs, platform resume support, MURAM allocation from `qe_common.c`, and QE register/layout definitions from `<soc/fsl/qe/immap_qe.h>` and `<soc/fsl/qe/qe.h>`.

## Integration Points
QE protocol drivers call `qe_issue_cmd()`, `qe_setbrg()`, clock parsing, SNUM allocation, and firmware accessors. `qe_tdm.c` uses `qe_clock_source()`. `qe_common.c` is initialized from `qe_reset()`. The optional platform driver reinitializes QE on resume for PPC 85xx systems when QE did not stay alive during sleep.

## Risks
`qe_issue_cmd()` returns a boolean success value despite using an `int` return type, which callers must interpret carefully. Firmware validation assumes version 1 layout and uses structure sizes plus microcode counts to locate the CRC. Reset panics if SDMA initialization fails. SNUM allocation is protected, but `qe_put_snum()` clears the bitmap without taking `qe_lock`.

## Test/Build Signals
Successful init requires an `fsl,qe` or legacy QE node and valid register mapping. Runtime signs include successful command completion, nonzero BRG clock when device tree provides it, valid SNUM counts, and firmware upload logs without CRC or length errors.
