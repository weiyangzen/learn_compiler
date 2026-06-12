# Research: sources/linux/drivers/mtd/nand/raw/renesas-nand-controller.c

## Purpose

`renesas-nand-controller.c` implements the Evatronix/Renesas R-Car Gen3 and RZ/N1 raw NAND controller. It supports multiple chip-selects, custom generic operation sequencing, SDR timing programming, optional IRQ or polling completion, DMA-backed full-page hardware ECC, FIFO-backed subpage ECC operations, and MTD child registration from device tree.

## Important APIs/Data Structures

- `struct rnandc` stores controller-wide state: raw NAND controller, device, register base, external clock rate, assigned chip-select bitmap, chip list, completion, polling mode, and shared DMA buffer.
- `struct rnand_chip` embeds one NAND chip and per-chip selected-die, control/ECC/timing register templates, and flexible chip-select array.
- `struct rnandc_op` is the internal operation descriptor written into command, address, data-size, ECC-offset, and generic-sequence registers.
- `rnandc_ops` provides `.attach_chip`, `.exec_op`, and `.setup_interface`.
- `rnandc_read_page_hw_ecc()` and `rnandc_write_page_hw_ecc()` perform full-page DMA ECC operations.
- `rnandc_read_subpage_hw_ecc()` and `rnandc_write_subpage_hw_ecc()` perform FIFO-based subpage ECC operations.
- `rnandc_exec_op()` directly translates NAND core operations into the controller generic sequence format.

## Control Flow

Probe allocates the controller, maps registers, enables runtime PM, reads external NAND clock `eclk`, disables interrupts, obtains an optional IRQ or chooses polling, sets a 32-bit DMA mask, clears FIFO state, and initializes all child chips. Child initialization parses one or more `reg` chip-selects, validates uniqueness, initializes the chip, requires an MTD label, scans all selected dies, resizes the shared DMA buffer, registers the MTD device, and adds it to the controller list.

For normal `exec_op`, the driver selects the target, builds command/address/data/delay phases, triggers the operation, transfers FIFO data if present, then waits for controller and memory ready status. For hardware ECC full-page reads/writes, it selects the target, enables correction, maps the shared buffer for DMA, programs operation and DMA registers, waits for IRQ/polling completion, unmaps DMA, disables correction, and updates ECC stats.

## Dependencies

The driver depends on OF child nodes, raw NAND core operations, MTD OOB layout helpers, DMA mapping, optional IRQs, runtime PM, clocks, MMIO polling, and completion primitives.

## Integration Points

- Device-tree compatibles: `renesas,rcar-gen3-nandc` and `renesas,rzn1-nandc`.
- Child NAND nodes provide `reg` chip-select arrays and MTD labels.
- Standard NAND timing negotiation calls `rnandc_setup_interface()`.
- Hardware ECC integrates through NAND ECC callbacks and `rnandc_ooblayout_ops`.
- If no IRQ is present, completion falls back to polling `INT_STATUS_REG`.

## Risks

- Small-page devices are rejected, and page sizes above 16 KiB are unsupported.
- Hardware ECC supports only specific chunk sizes (256, 512, 1024) and strengths (2, 4, 8, 16, 24, 32).
- ECC correction count is page-wide, not per chunk, so reported max bitflips are approximate.
- `rnandc_exec_op()` manually enforces command/address/data phase limits; unusual NAND operation sequences may return `-EOPNOTSUPP`.
- Subpage FIFO paths busy-wait on FIFO state and rely on transfer lengths being word-aligned for the repeated IO helpers.
- The shared DMA buffer is resized across chips and must be large enough for the maximum registered page plus OOB size.

## Test/Build Signals

- Build requires raw NAND, OF, runtime PM, clocks, DMA mapping, and interrupt support.
- Probe should verify runtime PM resume, `eclk` rate acquisition, optional IRQ/polling mode, 32-bit DMA mask, child scan, and MTD registration.
- Tests should cover multi-CS chips, timing negotiation, generic command sequences, full-page ECC read/write, subpage read/write, OOB layout, polling fallback, uncorrectable erased-page handling, and suspend-like runtime PM transitions.
