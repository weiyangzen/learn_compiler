# Research: sources/linux/drivers/mtd/nand/raw/intel-nand-controller.c

## Purpose
This file implements Intel LGM External Bus Unit NAND controller support. It combines a byte-wise EBU NAND command path with a high-speed NAND ECC/DMA page path, registers one raw NAND chip, configures bus timings, and exposes an MTD device.

## Important APIs/Data Structures
`struct ebu_nand_controller` owns the `nand_controller`, one `nand_chip`, EBU and HSNAND register bases, TX/RX DMA channels, completion, clock, high-speed NAND parameter word, selected CS, and per-CS chip address information. `struct ebu_nand_cs` stores chip-address mapping and address-select base.

Controller callbacks are `ebu_nand_attach_chip()`, `ebu_nand_set_timings()`, and `ebu_nand_exec_op()`. ECC page callbacks are `ebu_nand_read_page_hwecc()` and `ebu_nand_write_page_hwecc()`. OOB layout reserves the first eight OOB bytes before ECC at `HSNAND_ECC_OFFSET`.

## Control Flow
Probe maps named `ebunand` and `hsnand` resources, reads the child NAND `reg` chip select, maps the named `nand_csN` window, enables the clock, requests TX/RX DMA channels, programs `EBU_ADDR_SEL`, binds the child node to the NAND chip, installs controller ops, scans, and registers the MTD.

`exec_op` selects the chip and interprets each NAND operation instruction by writing command bytes with CLE offsets, address bytes with ALE offsets, copying data byte-by-byte through `ebu_read_buf()` or `ebu_write_buf()`, and polling ready. Hardware-ECC page reads and writes use `ebu_nand_trigger()` to program HSNAND address, OOB message registers, interrupt mask, ECC enable, chip select, direction, and GO bit, then transfer a full page via DMA. Writes optionally load the first eight OOB bytes into CMSG registers.

## Dependencies
The file depends on raw NAND, MTD, OF child nodes, named platform resources, clocks, DMAEngine, DMA mapping, completion, iopoll, and SDR timing helpers. It uses `nand_get_sdr_timings()` to convert NAND timing configuration into EBU bus cycles.

## Integration Points
The OF compatible is `intel,lgm-ebunand`. The child NAND node supplies chip select and MTD label information. The NAND core invokes `setup_interface`, `exec_op`, and `attach_chip`; MTD uses the installed OOB layout and ECC page hooks after scanning.

## Risks
`ebu_dma_start()` maps buffers using the DMA channel device but unmaps with `ebu_host->dev`, which may differ from the mapping device. The successful DMA path returns without unmapping the buffer, while error paths unmap; this is a likely DMA mapping leak. `ebu_nand_waitrdy()` receives microseconds in some paths despite its `timeout_ms` parameter name, so timeout units are easy to misuse. Attach supports a constrained ECC geometry table and rejects unsupported OOB, page, or block geometry.

## Test/Build Signals
Build with DMAEngine and raw NAND enabled. Runtime signals include successful mapping of all named resources, DMA channel acquisition, `nand_scan()` success, SDR timing programming, page read/write through HSNAND DMA, OOB CMSG preservation, and byte-wise command operations such as ID/status/reset through `exec_op`.
