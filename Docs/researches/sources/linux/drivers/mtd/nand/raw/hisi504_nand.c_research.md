# Research: sources/linux/drivers/mtd/nand/raw/hisi504_nand.c

## Purpose
This file implements the Hisilicon HINFC504 raw NAND controller driver. It binds to the `hisilicon,504-nfc` device-tree compatible, exposes one `nand_chip`, registers an MTD device named `hisi_nand`, and drives NAND command, address, data, DMA, interrupt, ECC, OOB, and power-management behavior through HINFC504-specific registers.

## Important APIs/Data Structures
The core private state is `struct hinfc_host`, which embeds `struct nand_chip` and stores controller register bases (`iobase` and `mmio`), DMA buffer state, current NAND command, cached address cycles, selected chip, interrupt status, and a completion used by DMA IRQ handling. `hinfc_read()` and `hinfc_write()` are the local register access helpers.

Important NAND callbacks include `hisi_nfc_cmdfunc()`, `hisi_nfc_select_chip()`, `hisi_nfc_read_byte()`, `hisi_nfc_write_buf()`, and `hisi_nfc_read_buf()`. ECC integration is installed by `hisi_nfc_ecc_probe()` through `chip->ecc.read_page`, `chip->ecc.read_oob`, and `chip->ecc.write_page`. The controller-level entry point is `hisi_nfc_attach_chip()` via `hisi_nfc_controller_ops`.

## Control Flow
Probe allocates `hinfc_host`, maps the control and buffer resources, initializes legacy NAND callbacks, calls `hisi_nfc_host_init()`, requests the IRQ, assigns controller ops to `chip->legacy.dummy_controller`, then calls `nand_scan()` and `mtd_device_register()`.

The legacy command path records the command in `host->command`, builds address cycles with `set_addr()`, and dispatches to command helpers. Page read and OOB read call `hisi_nfc_send_cmd_readstart()`, which programs address registers, sets logical read bounds, starts a DMA read, and caches the address to skip duplicate transfers. Page program calls `hisi_nfc_send_cmd_pageprog()`, which starts a DMA write. Erase, read-id, status, and reset use direct operation-register sequences and wait for controller ready. DMA completion is signaled in `hinfc_irq_handle()` when `HINFC504_INTS_DMA` arrives.

ECC page reads invoke normal NAND page read operations, pull OOB into `chip->oob_poi`, then interpret `host->irq_status` for uncorrectable or corrected errors. Only the 16-bit strength case has implemented bitflip accounting.

## Dependencies
The driver depends on the raw NAND core, platform-device probing, OF matching, memory-mapped I/O, coherent DMA allocation, IRQ completions, and optional PM sleep hooks. It uses raw NAND helpers such as `nand_scan()`, `nand_cleanup()`, `nand_read_page_op()`, `nand_read_oob_op()`, `nand_prog_page_begin_op()`, and `nand_prog_page_end_op()`.

## Integration Points
The device tree supplies the controller node and two memory resources. The NAND core calls the legacy command and buffer callbacks, then `attach_chip` after device identification. MTD registration publishes the resulting flash device. PM integration resets each target on resume and restores timing width configuration.

## Risks
The ECC implementation is narrow: `hisi_ooblayout_ecc()` returns `-ENOTSUPP`, only 2 KiB page size is accepted, and only 16-bit ECC strength has correction-stat parsing. `hisi_nfc_attach_chip()` calls `hisi_nfc_ecc_probe()` but does not check its return value, so unsupported ECC settings may not abort attach as intended. `hisi_nfc_suspend()` appears to return success when the controller status is not ready and DMA is still started, which is a suspicious condition for suspend readiness. DMA timeout handling logs but does not propagate an error from `hisi_nfc_dma_transfer()`.

## Test/Build Signals
Build coverage should include platform-driver compilation with PM enabled and disabled. Runtime smoke signals are successful IRQ request, `nand_scan()` success for 2 KiB page NAND, MTD registration, page read/write/erase cycles, and ECC interrupt paths for corrected and uncorrectable reads. Negative tests should cover unsupported page sizes and ECC strengths because those are explicitly rejected.
