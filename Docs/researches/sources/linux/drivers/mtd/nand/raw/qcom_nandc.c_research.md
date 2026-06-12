# Research: sources/linux/drivers/mtd/nand/raw/qcom_nandc.c

## Purpose

`qcom_nandc.c` is the Qualcomm NAND controller driver for IPQ and SDX/QPIC variants. It implements on-host ECC, controller-specific codeword layouts, ADM/BAM DMA descriptor programming through QPIC common helpers, raw and ECC page/OOB operations, bad-block marker access, limited `exec_op` command support, boot-partition layout fixups, and multi-child NAND registration.

## Important APIs/Data Structures

- `struct qcom_nand_host` wraps one NAND chip and stores chip-select, codeword geometry, ECC byte counts, register templates, status, boot partitions, and layout flags.
- `struct qcom_op` is a parsed `exec_op` transfer with command/address/data/wait fields.
- `struct qcom_nand_boot_partition` records boot partition page ranges that require a 512-byte codeword data layout.
- `qcom_nand_attach_chip()` chooses ECC configuration, sets codeword and OOB layout geometry, installs ECC callbacks, and allocates BAM transactions based on maximum codewords per page.
- `read_page_ecc()`, `parse_read_errors()`, `check_for_erased_page()`, and `qcom_nandc_read_cw_raw()` implement ECC reads, status interpretation, and erased-page recovery.
- `qcom_nandc_write_page()`, `qcom_nandc_write_page_raw()`, and `qcom_nandc_write_oob()` implement controller-specific DMA writes.
- `qcom_op_parser` maps read-id, status, ONFI parameter, erase/reset, and page-program-related command sequences into controller operations.

## Control Flow

Probe allocates `struct qcom_nand_controller` plus a trailing raw NAND controller, loads variant properties from OF match data, gets core/aon clocks, parses ADM CRCI properties when BAM is unavailable, maps registers, maps the register resource for DMA, enables clocks, allocates common controller resources, configures global controller state, and scans available child NAND nodes. Each child becomes a `qcom_nand_host`, gets a `reg` chip-select and MTD name, installs custom bad-block callbacks, scans the chip, registers MTD partitions, and optionally parses `qcom,boot-partitions`.

ECC reads set address/register templates, queue DMA descriptors for each codeword, read data/OOB locations, submit descriptors, and parse flash/buffer/erased-codeword status words. Writes similarly queue page setup, data DMA, command execution, status reads, and final NAND program-end checks. Generic `exec_op` calls are accepted only for supported commands and dispatched through specialized handlers.

## Dependencies

This driver depends on `linux/mtd/nand-qpic-common.h` for the shared Qualcomm controller structure, register fields, DMA helpers, BAM transaction management, and constants. It also depends on clocks, DMA mapping, DMA engine/QCOM ADM/BAM APIs, OF child nodes, raw NAND, and MTD partition parsers including `qcomsmem`.

## Integration Points

- Device-tree compatibles include `qcom,ipq806x-nand`, `qcom,ipq4019-nand`, `qcom,ipq6018-nand`, `qcom,ipq8074-nand`, and `qcom,sdx55-nand`.
- Child NAND nodes provide `reg` and optional `qcom,boot-partitions`.
- Partition probing uses `cmdlinepart`, `ofpart`, and `qcomsmem`.
- QPIC common helpers perform register DMA list construction and descriptor submission.
- NAND core integration uses `nand_controller_ops` for attach and `exec_op`, plus custom ECC and bad-block callbacks.

## Risks

- Codeword geometry is subtle: ECC mode, bus width, QPIC version, and boot partition state all change data/OOB placement.
- Boot-partition fixup mutates cached register templates at runtime; page-range parsing errors or off-by-one range checks can affect all later IO.
- Erased-page handling differs between BCH and RS ECC and depends on controller status or special marker bytes.
- The driver relies on common QPIC helper allocation and DMA behavior that is not defined in this file.
- Bad-block marker operations bypass normal ECC paths and read/write the last codeword raw.
- `exec_op` support is intentionally limited; unsupported command sequences return `-EOPNOTSUPP`.

## Test/Build Signals

- Build requires raw NAND, QPIC common support, QCOM DMA/BAM/ADM dependencies, OF, clocks, and MTD partition parsers.
- Probe signals include successful clock enable, DMA resource mapping, common allocation, child scan, and MTD registration.
- Functional testing should cover BCH 4-bit, BCH 8-bit, RS 4-bit, BAM and non-BAM variants, QPIC v1/v2 read locations, raw/ECC page IO, OOB-only writes, erased-page bitflip recovery, bad-block marking, boot partition fixup, and status after page program.
