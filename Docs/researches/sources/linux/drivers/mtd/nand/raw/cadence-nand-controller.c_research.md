# Research: sources/linux/drivers/mtd/nand/raw/cadence-nand-controller.c

## Purpose

This file implements the platform/Device Tree driver and raw NAND controller backend for the Cadence HPNFC NAND flash controller. It bridges the Linux raw NAND controller API to Cadence hardware command paths: CDMA for page program/read and block erase, generic command mode for arbitrary NAND operations, PIO/slave-DMA data movement for generic transfers, and controller-managed BCH ECC.

## Important APIs/Data Structures

- `struct cdns_nand_ctrl` is the controller state: device, `nand_controller`, register window, I/O data window, CDMA descriptor, bounce buffer, IRQ state, DMA channel, runtime hardware capabilities, BCH ECC capability tables, clock rate, selected chip, and chip list.
- `struct cdns_nand_chip` wraps `struct nand_chip` with per-chip timings, chip-select list, sector layout, bad-block marker placement, OOB availability, and ECC strength index.
- `struct cadence_nand_cdma_desc` is the hardware command DMA descriptor, including flash pointer, bank, command type/flags, memory pointer, completion status, sync fields, and optional control-data pointer.
- `struct cadence_nand_irq_status` carries controller, thread-completion, and thread-error interrupt masks/statuses.
- Main NAND hooks are `cadence_nand_exec_op`, `cadence_nand_attach_chip`, `cadence_nand_setup_interface`, ECC read/write callbacks, raw OOB/page callbacks, and OOB layout callbacks.
- Driver entry points are `cadence_nand_dt_probe`, `cadence_nand_dt_remove`, and `module_platform_driver(cadence_nand_dt_driver)`.

## Control Flow

Probe matches `cdns,hp-nfc`, allocates `struct cadence_nand_dt`, maps the controller register region and NAND data/I/O resource, reads the `nf_clk` rate and optional board delay, then calls `cadence_nand_init`. Initialization allocates a coherent CDMA descriptor, allocates a temporary buffer, requests the shared IRQ, initializes IRQ synchronization, waits for hardware bootstrap completion, reads hardware capabilities and BCH ECC capability registers, optionally requests a DMA memcpy channel, maps the I/O resource for DMA, initializes the NAND controller, and scans/registers each child NAND node.

Each child node is initialized by `cadence_nand_chip_init`: it validates `reg` chip-select entries against the hardware bank count, prevents duplicate chip-select assignment, sets the flash node and controller, defaults ECC to on-host, calls `nand_scan`, registers the MTD device, and links the chip into the controller list.

Operationally, `cadence_nand_exec_op` parses NAND operation instructions through `cadence_nand_op_parser`. Generic command helpers issue command/address/data/wait-ready sequences for non-page operations. Page reads, writes, OOB accesses, and erases build CDMA descriptors, configure transfer sizes, program ECC and skip-byte registers, submit the descriptor, and wait on thread/controller interrupts. Raw page/OOB paths rearrange payload and OOB bytes around the bad-block marker and ECC layout. Timing setup derives asynchronous or NV-DDR register values from NAND interface timing data and the controller clock.

## Dependencies

The driver depends on Linux raw NAND and MTD APIs, Device Tree/platform probing, register MMIO helpers, interrupt completions/spinlocks, coherent DMA allocation, dmaengine slave channel access, resource DMA mapping, `FIELD_GET`/`FIELD_PREP`, and NAND ECC capability selection. It uses only the hardware resources provided by the platform node: register memory, NAND data memory, IRQ, `nf_clk`, child `reg` chip-selects, and optional `cdns,board-delay-ps`.

## Integration Points

- Registers as a platform driver named `cadence-nand-controller`.
- Exposes a `nand_controller_ops` table with `attach_chip`, `exec_op`, and `setup_interface`.
- Uses child DT nodes as NAND chips and the child `reg` properties as chip-select assignments.
- Integrates with the MTD layer through `nand_scan`, `mtd_device_register`, and `mtd_set_ooblayout`.
- Uses the generic raw NAND ECC chooser with controller-populated BCH strengths and step sizes.
- DMA integration covers a coherent CDMA descriptor, optional dmaengine channel, and DMA mapping of the controller I/O window.

## Risks

- `cadence_nand_init` dereferences `cdns_ctrl->dmac->device` unconditionally after optional channel acquisition, so configurations where `caps1->has_dma` is false or channel request handling leaves `dmac` unset would be fragile.
- ECC/OOB layout is tightly coupled to BCH metadata size, bad-block marker length, sector count, and skip-byte programming; mistakes can corrupt OOB markers or ECC bytes.
- The command paths depend on precise interrupt masks and completion ordering; stale IRQ state or missed SDMA/CDMA events can produce timeouts.
- Timing calculations are complex and hardware-revision sensitive, especially around PHY/DLL and NV-DDR modes.
- The driver assumes 32-bit DMA mask setup in attach and rejects 64-bit data DMA width on non-64-bit builds.

## Test/Build Signals

- Build coverage requires the platform driver to compile with raw NAND, MTD, OF/platform, DMA mapping, and dmaengine support.
- Probe-time signals include successful MMIO mapping, IRQ request, controller initialization completion, BCH metadata size at least 4 bytes, supported ECC step size, child chip-select validation, `nand_scan`, and MTD registration.
- Runtime health is visible through CDMA/SDMA timeout/error messages, ECC configuration failures, unsupported sector-size errors, and MTD ECC corrected/failed counters.
- Removal should unregister every MTD device, clean NAND chips, unmap DMA resources, disable IRQs, free buffers/descriptors, and release the DMA channel.
