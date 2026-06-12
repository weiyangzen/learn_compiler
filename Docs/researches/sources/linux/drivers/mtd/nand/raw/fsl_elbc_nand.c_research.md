# Research: sources/linux/drivers/mtd/nand/raw/fsl_elbc_nand.c

## Purpose
This driver supports NAND chips attached to Freescale Enhanced Local Bus Controller Flash Control Machine banks. It maps an eLBC chip-select window into the raw NAND framework, programs FCM command/address registers for common NAND operations, optionally uses eLBC hardware ECC, and registers partitions through standard MTD parsers.

## Important APIs/Data Structures
- `struct fsl_elbc_mtd`: per-chip state with `nand_chip`, shared LBC controller pointer, chip-select bank, mapped chip buffer, page-size mode, and cached FMR configuration.
- `struct fsl_elbc_fcm_ctrl`: shared controller state containing `nand_controller`, per-bank chip pointers, current FCM buffer address, column/index/read counters, status/MDR state, OOB flag, and max bitflip result.
- `fsl_elbc_cmdfunc()`: legacy NAND command dispatcher that translates NAND commands into FIR/FCR/FBCR/FPAR/FBAR sequences.
- `fsl_elbc_read_page()`, `fsl_elbc_write_page()`, and `fsl_elbc_write_subpage()`: hardware-ECC page hooks.
- `fsl_elbc_ooblayout_ops` and custom BBT descriptors: reserve OOB locations compatible with eLBC ECC.

## Control Flow
Probe requires the global LBC controller to exist, maps the OF resource, matches it to an FCM chip-select bank, allocates or reuses the shared FCM controller, maps the chip window, names the MTD device, initializes legacy NAND callbacks, installs controller attach ops, runs `nand_scan()`, and registers partitions using `cmdlinepart`, `RedBoot`, then `ofpart`. During command execution, `set_addr()` programs page/block address registers and chooses the FCM RAM buffer, `fsl_elbc_cmdfunc()` programs the FCM instruction sequence, and `fsl_elbc_run_command()` starts the operation through `lsor`, waits on the LBC IRQ status, and harvests ECC status. Remove unregisters MTD, cleans NAND, unmaps the chip window, and frees the shared controller when no chips remain.

## Dependencies
- Shared Freescale local bus controller globals and registers from `<asm/fsl_lbc.h>`.
- Raw NAND legacy callback interfaces, MTD partition parsing, OF address helpers, and interrupt-driven wait queues supplied by the parent LBC controller.
- Big-endian register accessors such as `in_be32()` and `out_be32()`.

## Integration Points
- Integrates with the LBC controller through `fsl_lbc_ctrl_dev`, `ctrl->regs`, `ctrl->irq_wait`, and `ctrl->irq_status`.
- Uses raw NAND attach logic to choose hardware ECC when `BR_DECC_CHK_GEN` is configured, otherwise falls back to soft Hamming ECC.
- Registers flash-resident BBT descriptors to avoid collisions between generic BBT locations and eLBC ECC bytes.
- Exposes OF compatible `fsl,elbc-fcm-nand`.

## Risks
- The source contains duplicated declarations and duplicated format text in the probe/logging area, which is a build-quality risk in this snapshot.
- Only 512-byte and 2048-byte page sizes are supported; other page sizes return `-ENOTSUPP`.
- Hardware ECC reports only coarse corrected-bit information and contains a FIXME for per-subpage bitflip accounting.
- The shared controller state is global per LBC and serialized only around allocation/free, so command state assumes one active operation at a time.
- The driver relies on the parent LBC interrupt path; missed IRQ status produces command timeouts or false failures.

## Test/Build Signals
- Compile coverage should catch the duplicated local declarations visible in this file.
- Runtime probe should log the matched eLBC bank and MTD resource address.
- Hardware tests should cover READID/PARAM, READ0/READOOB, erase/program/status, hardware-ECC correction and failure accounting, partition parser precedence, and driver remove with multiple banks.
