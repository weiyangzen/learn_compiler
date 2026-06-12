# Research: sources/linux/drivers/mtd/nand/raw/fsmc_nand.c

## Purpose
This driver supports NAND devices attached to ST/SPEAr Flexible Static Memory Controller NAND banks. It maps separate data/command/address windows, programs FSMC timing and ECC registers, optionally uses DMA for buffer transfers, supports older 1-bit ECC and revision-8 BCH-style ECC, and registers the resulting raw NAND MTD device.

## Important APIs/Data Structures
- `struct fsmc_nand_data`: controller state with `nand_controller`, AMBA-style PID, `nand_chip`, bank, clock, DMA channels/completion, timing table, physical data address, and mapped data/command/address/register windows.
- `struct fsmc_nand_timings`: compact timing register fields for TCLR, TAR, THIZ, THOLD, TWAIT, and TSET.
- `fsmc_setup_interface()` and `fsmc_calc_timings()`: derive FSMC timings from NAND SDR timing requirements.
- `fsmc_exec_op()`: direct `exec_op` implementation using memory-mapped command/address/data windows and optional DMA.
- `fsmc_read_page_hwecc()`, `fsmc_bch8_correct_data()`, and `fsmc_correct_ecc1()`: ECC-specific read/correction paths.
- `fsmc_ecc1_ooblayout_ops` and `fsmc_ecc4_ooblayout_ops`: OOB placement for the two hardware ECC schemes.

## Control Flow
Probe parses DT properties such as `bank-width`, `nand-skip-bbtscan`, optional legacy `timings`, and bank number; maps named resources `nand_data`, `nand_addr`, `nand_cmd`, and `fsmc_regs`; enables the clock; reads the AMBA-style PID; optionally acquires DMA channels; applies fixed timings if provided; initializes NAND controller ops; runs `nand_scan()`; and registers the MTD device. `exec_op` writes command/address bytes to dedicated windows, transfers data by programmed I/O or DMA, and waits with `nand_soft_waitrdy()`. Attach logic selects ECC behavior by controller revision and requested engine. Suspend disables the clock; resume re-enables it, reapplies timings, and resets NAND.

## Dependencies
- Raw NAND, MTD, MTD ABI, software Hamming helper, DMA engine, clock, OF, platform resource, and AMBA ID macros.
- Named memory resources in the platform device.
- Optional DMA memcpy channels if `host->mode` is set to `USE_DMA_ACCESS`.

## Integration Points
- OF compatible strings are `st,spear600-fsmc-nand` and `stericsson,fsmc-nand`.
- Uses raw NAND controller `attach_chip`, `exec_op`, and `setup_interface` hooks.
- Registers an MTD named `nand` with no explicit partition table from this file.
- PM hooks coordinate FSMC clock state with NAND reset and timing restoration.

## Risks
- The source snapshot includes duplicated `if (nand->ecc.engine_type == NAND_ECC_ENGINE_TYPE_INVALID)` and a stray comment terminator before `fsmc_write_buf()`, both of which are build risks.
- `host->mode` is never set from DT in this file, so DMA paths may be unreachable unless initialized externally.
- BCH8 correction uses controller status/index registers directly and includes erased-page heuristics that must match hardware behavior.
- Timing calculation rejects SDR modes with `tRC_min < 30000` and clamps several fields to register masks.
- OOB layouts are accepted only for a fixed set of OOB sizes.

## Test/Build Signals
- Compile testing is important because this snapshot contains syntax/control-flow anomalies.
- Runtime validation should cover resource-name lookup, bank selection, SDR timing negotiation, 8/16-bit bus operation, ECC1 and revision-8 ECC paths, DMA fallback/timeout behavior if enabled, suspend/resume, and MTD registration/removal.
