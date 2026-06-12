# Research: sources/linux/drivers/mtd/nand/raw/pl35x-nand-controller.c

## Purpose

`pl35x-nand-controller.c` implements the ARM/Xilinx PL35x/PL353 SMC NAND controller driver. It supports modern `exec_op` NAND operations, per-chip timing configuration, optional on-host 1-bit/512-byte hardware ECC for small pages, software/on-die/no-ECC modes, flash BBT descriptors, and one NAND chip-select.

## Important APIs/Data Structures

- `struct pl35x_nandc` stores SMC configuration registers, NAND IO registers, the raw NAND controller, chip list, selected chip, assigned chip-select bitmap, and a temporary ECC buffer.
- `struct pl35x_nand` stores one NAND chip plus chip-select, address cycle count, saved ECC config, and timing register value.
- `pl35x_nandc_ops` provides `.attach_chip`, `.exec_op`, and `.setup_interface`.
- `pl35x_nand_exec_op()` converts NAND sub-operations into PL35x command/data-phase register accesses.
- `pl35x_nand_read_page_hwecc()` and `pl35x_nand_write_page_hwecc()` implement custom page IO because the hardware requires `ECC_LAST` on the last data access.
- `pl35x_nand_correct_data()` decodes the PL35x 1-bit Hamming-style ECC difference and flips the faulty data bit.

## Control Flow

Probe allocates the controller, maps the parent AMBA SMC configuration registers and the platform NAND IO window, resets controller state, and initializes child NAND chips from DT. Each child `reg` value becomes a chip-select after validation against `PL35X_NAND_MAX_CS`. During NAND scan, attach computes address cycles, selects ECC behavior, and installs page callbacks if on-host ECC is requested. Generic operations are parsed by `pl35x_nandc_op_parser`, then issued as a command phase followed by optional data phase and interrupt polling. Remove unregisters and cleans all registered chips.

## Dependencies

The driver depends on an AMBA parent device for SMC configuration registers, a platform resource for NAND IO, OF child nodes, raw NAND core `exec_op`, MTD OOB layout helpers, clock lookup of parent `"memclk"` for SDR timing conversion, and MMIO polling for controller interrupts and ECC completion.

## Integration Points

- Device-tree compatible: `arm,pl353-nand-r2p1`.
- Child NAND nodes provide `reg` chip-selects and standard raw NAND properties.
- MTD OOB layout is either the 16-byte legacy Xilinx layout or the common large-page layout.
- Hardware ECC page callbacks integrate through `chip->ecc.read_page` and `chip->ecc.write_page`.

## Risks

- Only one chip-select is supported (`PL35X_NAND_MAX_CS` is 1).
- Hardware ECC is limited to 512-byte through 2 KiB pages and 1-bit correction per 512 bytes.
- The controller-specific `ECC_LAST` requirement forces custom page routines; changes to data transfer sizing can silently break ECC completion.
- Timing setup obtains `memclk` with `of_clk_get_by_name()` but does not release the clock reference in this file.
- Polling timeouts are one second for SMC interrupt/ECC conditions and report errors only after the controller has already been programmed.
- OOB support is limited to 16- or 64-byte OOB sizes in hardware ECC mode.

## Test/Build Signals

- Build requires raw NAND, OF platform, AMBA bus, clocks, and MTD OOB helpers.
- Probe should validate parent SMC mapping, child `reg`, and `nand_scan()`/MTD registration.
- Tests should cover `exec_op` parser patterns, SDR timing modes, software ECC fallback, hardware ECC read/write/correction, OOB layouts, and timeout handling for missing controller interrupts.
