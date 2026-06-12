# Research: sources/linux/drivers/mtd/nand/raw/vf610_nfc.c

## Purpose

`vf610_nfc.c` implements the Freescale/NXP VF610 NAND Flash Controller driver, also described as covering MPC5125, MCF54418, and Kinetis K70 hardware variants. The implemented OF match is VF610-focused, with an `exec_op` parser for command operations and special page callbacks for controller hardware ECC.

## Important APIs/Data Structures

- `struct vf610_nfc` embeds `nand_controller`, one `nand_chip`, device/register/clock state, command completion, variant ID, `data_access` endianness flag, and selected ECC mode.
- Register helper functions wrap read/modify/write of NFC registers and bit fields.
- SRAM buffer helpers `vf610_nfc_rd_from_sram()` and `vf610_nfc_wr_to_sram()` optionally swap 32-bit words to handle controller big-endian storage on little-endian kernels.
- `vf610_nfc_op_parser` accepts command/address/data/second-command/wait sequences in the order the hardware requires.
- On-host hardware ECC supports only page-sized 2 KiB steps with 24-bit or 32-bit strength, represented by `ECC_45_BYTE` or `ECC_60_BYTE`.

## Control Flow

Probe allocates the controller, sets MTD metadata, obtains IRQ, maps registers, enables the clock, reads match data, finds exactly one `fsl,vf610-nfc-nandcs` child, sets `NAND_NO_SUBPAGE_WRITE`, requests IRQ, preinitializes controller config, initializes the NAND controller, scans one chip, stores drvdata, and registers MTD.

Generic operations call `vf610_nfc_exec_op()`, which selects the target CS and delegates to the parser. `vf610_nfc_cmd()` walks a parsed sub-operation, builds command/address/code fields, copies write data into SRAM, starts the controller, and copies read data from SRAM after completion.

Hardware-ECC page read/write bypasses generic op parsing for full-page operations. Reads issue READ0/READSTART with ECC enabled, copy main/OOB data from SRAM, disable ECC, then inspect the ECC status stored near the end of SRAM. Failed ECC status triggers OOB reread and erased-page checking. Writes copy data to SRAM, run SEQIN/PAGEPROG with ECC enabled, then check NAND status.

Attach initializes controller config, handles flash-BBT-in-flash by suppressing OOB BBT, enforces SRAM and ECC constraints, installs large-page OOB layout, chooses ECC mode from strength, and installs page/raw/OOB callbacks.

## Dependencies

- Raw NAND, MTD, OF, platform, clocks, IRQ completions, and endian helpers.
- OF compatible `fsl,vf610-nfc`; child node compatible `fsl,vf610-nfc-nandcs`.
- NAND core helpers for raw page/OOB operations, status operations, and erased ECC chunk checks.

## Integration Points

- The driver supports a single NAND chip child. VF610 target selection writes chip-select and RB bits into the row-address register.
- `data_access` coordinates endianness behavior between full page/OOB accesses and small command data accesses.
- Suspend disables the clock; resume enables it and re-runs controller preinit/init.
- MTD name defaults to `vf610_nfc`.

## Risks

- Documented limitations are significant: no DMA or pipelining, pages over 2 KiB unsupported, hardware ECC only for 2 KiB page with at least 64-byte OOB, and only 24/32-bit ECC strengths implemented.
- The attach check for unsupported hardware ECC requires exact page-sized ECC steps; bad DT ECC properties fail probe.
- Endianness handling is subtle and intentionally preserves historical page-access behavior.
- Command operations must follow the parser's strict order because the hardware command-code field cannot represent arbitrary sequences.
- ECC status consumes SRAM bytes at a fixed offset, reducing the maximum supported page+OOB size.

## Test/Build Signals

- Build requires raw NAND/MTD, OF, platform, clock, IRQ, and endian support.
- Tests should cover child-node discovery, command parser reads/writes, 8-bit forced access on 16-bit bus, full-page ECC read/write, raw page/OOB paths, erased-page ECC fallback, unsupported page/ECC configurations, suspend/resume, and IRQ timeout handling.
- Runtime signals include missing child node, unsupported flash page/HWECC messages, unsupported ECC strength, command timeout warnings, and status failure after page program.
