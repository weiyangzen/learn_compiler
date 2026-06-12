# Research: sources/linux/drivers/mtd/nand/raw/arasan-nand-controller.c

## Purpose

`arasan-nand-controller.c` implements the Arasan NAND flash controller driver used by Xilinx ZynqMP and compatible Arasan NFC hardware. It provides raw NAND `exec_op` support, chip-select management including GPIO chip selects, SDR/NV-DDR timing setup, DMA page I/O with hardware ECC assistance, software BCH correction for a hardware ECC reporting bug, chip discovery, and MTD registration.

## Important APIs/Data Structures

The main controller state is `struct arasan_nfc`, holding device, register base, controller and bus clocks, `struct nand_controller`, chip list, active clock, chip-select array, current/native/spare CS state. Per-chip state is `struct anand`, embedding `struct nand_chip` and storing ready/busy index, page-size encoding, timing/clock values, ECC configuration, address-cycle counts, BCH metadata, ECC buffers, and CS indexes. `struct anfc_op` is the internal register-programming description for one suboperation. Important ops are `anfc_exec_op()`, `anfc_setup_interface()`, `anfc_attach_chip()`, `anfc_detach_chip()`, `anfc_read_page_hw_ecc()`, `anfc_write_page_hw_ecc()`, `anfc_chip_init()`, `anfc_probe()`, and `anfc_remove()`.

## Control Flow

Probe allocates the controller, maps registers, resets interrupt state, enables the `controller` and `bus` clocks, sets a 64-bit DMA mask, parses chip selects, scans child NAND nodes, and stores driver data. Each child node supplies `reg` CS indexes, `nand-rb`, and a mandatory MTD label; `nand_scan()` then calls attach/setup hooks. Runtime `exec_op` first validates address/data constraints, selects the target CS, updates interface registers and bus clock, parses NAND instructions into `anfc_op`, triggers controller registers, waits for events or ready/busy, and transfers data through the data port for PIO operation types. Hardware-ECC page I/O uses DMA for page data, stores raw OOB, extracts hardware syndromes, runs software BCH decode/correction, updates ECC stats, and handles erased chunks.

## Dependencies

The driver depends on raw NAND core operation parsing and ECC APIs, BCH library support, clock framework, DMA mapping, GPIO descriptors, OF child-node parsing, MTD registration, I/O polling helpers, bitfield macros, and platform resources. Kconfig selects BCH for this driver and requires IOMEM and DMA support.

## Integration Points

The OF compatibles are `xlnx,zynqmp-nand-controller` and `arasan,nfc-v3p10`. The driver integrates with raw NAND through `nand_controller_ops`, with device tree through child NAND nodes and GPIO CS parsing, with MTD through `mtd_device_register()`, and with the NAND ECC framework through `nand_ecc_choose_conf()` and controller-provided `read_page`/`write_page` hooks.

## Risks

The controller cannot support arbitrary NAND operations: data-only operations, too-large transfers, unsupported packet sizes, and non-status `CMD+DATA_IN` patterns are rejected. Packet length must divide into supported step sizes. GPIO CS mode requires at least one usable native CS as a spare selection. Hardware BCH status is unreliable, so read correction depends on software BCH matching the hardware syndrome layout and bit ordering. Timing and clock changes are per-target and must not fail mid-operation. DMA mapping length includes optional OOB and must match buffer layout.

## Test/Build Signals

Build signals include successful compilation with BCH, clock, DMA, GPIO, OF, and raw NAND support. Runtime signals include successful probe for compatible nodes, valid CS/RB parsing, `nand_scan()` success for each child, MTD registration, no event or R/B timeout logs, correct SDR/NV-DDR timing selection, ECC stats increasing on injected correctable errors, `mtd` read/write/erase tests passing with hardware ECC, and complete cleanup of registered chips and GPIO CS descriptors on remove.
