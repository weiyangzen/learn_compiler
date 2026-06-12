# Research: sources/linux/drivers/spi/spi-qpic-snand.c

## Purpose

This file implements a Qualcomm QPIC SPI-NAND controller as a SPI-mem controller with integrated pipelined NAND ECC support. It maps common SPI-NAND operations onto QPIC NAND controller command, address, ECC, read-location, and BAM DMA descriptor sequences.

## Important APIs/data structures

- `struct qpic_spi_nand` links the generic QPIC NAND controller state with SPI controller state, MTD information, QPIC ECC config, ECC stats, NAND ECC engine, transfer buffers, command/address registers, codeword count, and flags describing raw/page/OOB operations.
- `struct qpic_ecc` stores ECC geometry and hardware register values for ECC-enabled and raw transfers.
- `struct qcom_ecc_stats` records corrected, bitflip, and failed ECC outcomes for completion reporting.
- `qcom_spi_mem_ops` implements SPI-mem `.supports_op` and `.exec_op`.
- `qcom_spi_mem_caps` advertises ECC capability to the SPI-mem/NAND stack.
- `qcom_spi_ecc_engine_ops_pipelined` implements NAND ECC engine init/cleanup/prepare/finish callbacks.

## Control flow

Probe allocates `qpic_spi_nand`, a QPIC ECC placeholder, and a SPI controller with embedded `qcom_nand_controller` state. It obtains matched QPIC properties, enables core/aon/iom clocks, maps the register resource and DMA resource, allocates common NAND controller resources, initializes SPI NAND controller registers, registers the on-host NAND ECC engine, configures SPI-mem capabilities and mode bits, then registers the SPI controller.

ECC init runs when the NAND layer configures the chip. `qcom_spi_ecc_init_ctx_pipelined()` chooses ECC step size and strength, allocates OOB buffer space, computes codeword layout and bad-block-marker position, installs the MTD OOB layout, reallocates the BAM transaction for the real codeword count, and precomputes hardware config registers.

SPI-mem operations enter `qcom_spi_exec_op()`. Page-like operations are routed to `qcom_spi_read_page()` or `qcom_spi_write_page()` depending on data direction. Non-page operations use `qcom_spi_io_op()` for reset, read ID, get/set feature, write enable, erase, read staging, and program execute. Opcode mapping is centralized in `qcom_spi_cmd_mapping()`.

Read/program helpers build BAM descriptor sequences by clearing previous state, programming command/address/config/ECC registers, configuring read locations per codeword, reading/writing FLASH buffer windows, submitting descriptors, and checking status/ECC errors. Raw, ECC data, and OOB-only paths have separate helpers because codeword and OOB layouts differ.

Remove unregisters the SPI controller, unregisters the ECC engine, frees common NAND controller resources, and unmaps the DMA resource.

## Dependencies

The driver depends on the Qualcomm common NAND controller support from `linux/mtd/nand-qpic-common.h`, SPI-NAND and SPI-mem APIs, MTD/NAND ECC engine APIs, DMA mapping/BAM descriptor helpers, clocks, OF match data, and platform resources. It is tightly coupled to QPIC register layout and BAM transaction helpers provided outside this file.

## Integration points

- Registered as platform driver `"qcom_snand"` matched by `"qcom,ipq9574-snand"`.
- Registers a SPI controller with SPI-mem ops and ECC mem capabilities.
- Registers an on-host hardware NAND ECC engine with pipelined integration.
- Uses common QPIC NAND controller allocation, register DMA, data DMA, descriptor submission, and cleanup helpers.
- Exposes MTD OOB layout operations through `mtd_set_ooblayout()`.

## Risks

- ECC geometry is constrained to 512-byte steps and 4-bit or 8-bit strength; unsupported NAND requirements fail init.
- Page, raw, and OOB paths duplicate detailed codeword math; incorrect offsets can corrupt data, OOB, or bad-block markers.
- The code duplicates one bad-block marker byte in raw last-codeword reads as a temporary compatibility workaround.
- BAM transactions are rebuilt after ECC configuration, so allocation failures after initial probe can surface during NAND setup.
- Opcode support is intentionally narrow; unsupported SPI-mem operations return `-EOPNOTSUPP`.

## Test/build signals

Build requires QPIC common NAND support, SPI-mem, SPI-NAND, MTD ECC engine, DMA, and platform OF support. Runtime signals include successful QPIC allocation/init, ECC engine registration, SPI controller registration, SPI-NAND probe through supported ops, read/program/erase descriptor submission without errors, and ECC stats correctly reflected in MTD read results.
