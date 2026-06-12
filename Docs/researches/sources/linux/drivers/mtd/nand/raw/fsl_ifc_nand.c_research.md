# Research: sources/linux/drivers/mtd/nand/raw/fsl_ifc_nand.c

## Purpose
This driver supports NAND devices behind the Freescale Integrated Flash Controller. It programs IFC NAND machine sequences, manages the IFC internal SRAM page buffers, handles IFC hardware ECC modes, accounts for corrected/uncorrectable reads, and exposes the device through raw NAND/MTD.

## Important APIs/Data Structures
- `struct fsl_ifc_mtd`: per-bank NAND state, including `nand_chip`, IFC controller pointer, chip-select bank, buffer-number mask, and mapped SRAM/chip window.
- `struct fsl_ifc_nand_ctrl`: shared NAND controller state with per-bank chips, current buffer pointer, page/column/index counters, OOB/ECC read flags, and max bitflips.
- `fsl_ifc_cmdfunc()`: legacy command dispatcher that emits IFC FIR/FCR/FBCR sequences for reads, writes, erase, status, READID, and parameter-page access.
- `fsl_ifc_run_command()`: starts IFC sequences, waits for interrupt-updated `nand_stat`, and reads ECCSTAT registers for full-page ECC reads.
- `check_erased_page()`: software erased-page validation when IFC reports uncorrectable ECC on erased data.
- `fsl_ifc_sram_init()`: version-specific internal SRAM initialization.

## Control Flow
Probe obtains the OF resource, matches it to an IFC NAND chip-select bank, allocates or reuses the shared controller, maps the bank window, enables IFC NAND machine events/interrupts, initializes chip callbacks and SRAM, attaches controller ops, runs `nand_scan()`, then registers partitions using command-line, RedBoot, and OF parsers. At runtime, `set_addr()` writes ROW/COL registers and selects the internal SRAM buffer, `fsl_ifc_cmdfunc()` programs the operation sequence, and `fsl_ifc_run_command()` starts the NAND machine and updates ECC stats. Remove unregisters MTD, cleans NAND, unmaps resources, and frees shared controller state when the reference counter reaches zero.

## Dependencies
- IFC controller globals and register layouts from `<linux/fsl_ifc.h>`.
- Raw NAND legacy callbacks and MTD partition APIs.
- OF address translation, memory mapping, wait queues, and `readx_poll_timeout()` for SRAM initialization.

## Integration Points
- Uses `fsl_ifc_ctrl_dev` for global/runtime registers, bank count, IRQ-updated status, and controller version.
- Honors hardware ECC configuration from CSOR bits and chooses 4-bit or 8-bit ECC per 512-byte step.
- Adjusts BBT descriptor offsets for 8-bit small-page NAND to avoid bad-block marker conflicts.
- Supports OF compatible `fsl,ifc-nand`, including a child node prefixed with `nand` for flash properties.

## Risks
- The source snapshot includes duplicated statements in `fsl_ifc_read_byte16()` and `fsl_ifc_chip_init()`, and the shared controller `counter` is decremented on remove but not visibly incremented on probe in the shown code.
- A file-scope `ifc_nand_ctrl` pointer mirrors controller state, so concurrency and multi-controller assumptions are delicate.
- ECC error reporting has hardware erratum handling and depends on software erased-page checks to avoid false failures.
- Only page sizes represented by IFC CSOR constants are accepted, and buffer masks differ by controller version.
- Event/interrupt status must be correctly maintained by the parent IFC driver or operations time out.

## Test/Build Signals
- Build should catch duplicated local declarations or malformed control flow in this snapshot.
- Runtime probe should log the IFC NAND resource address and bank.
- Validation should include 8-bit and 16-bit buses, 512/2K/4K/8K page settings, SRAM init on IFC 1.1/2.0 variants, ECC correction/failure accounting, erased-page reads, and partition parser behavior.
