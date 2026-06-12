# Research: sources/linux/drivers/mtd/nand/raw/technologic-nand-controller.c

## Purpose

`technologic-nand-controller.c` implements the Technologic Systems TS72xx NAND controller. It is a compact `exec_op` raw NAND driver using memory-mapped data, control, and busy address lines derived from one base region.

## Important APIs/Data Structures

- `struct ts72xx_nand_data` embeds `nand_controller`, `nand_chip`, base data pointer, control pointer, and busy pointer.
- Address-line constants derive control and busy windows from the mapped base: `BIT(22)` for control and `BIT(23)` for busy.
- `ts72xx_nand_exec_instr()` handles command, address, data in/out, and wait-ready NAND operation instructions.
- `ts72xx_nand_attach_chip()` rejects on-host ECC and defaults software ECC to Hamming.
- `ts72xx_nand_ops` exposes attach and `exec_op`.

## Control Flow

Probe allocates the controller, initializes the NAND controller, maps the first memory resource, derives control and busy pointers, requires exactly one child node, assigns that child as the flash node, defaults ECC to software, scans one chip, and registers MTD with partition parsing.

`exec_op` iterates the NAND operation's instructions unless `check_only` is set. Commands enable CLE, write the opcode, then leave NCE asserted. Address cycles enable ALE and write repeated bytes. Data transfers use repeated 8-bit IO. Wait-ready polls the busy window until bit 5 is set or the requested timeout expires.

Remove unregisters MTD, cleans up NAND, and releases the fwnode handle.

## Dependencies

- Raw NAND `exec_op` API and MTD platform NAND support headers.
- Generic fwnode child handling and OF compatible `technologic,ts7200-nand`.
- IO polling helpers for ready/busy.

## Integration Points

- The controller node must have one NAND child; probe rejects missing child nodes.
- Software Hamming ECC is the only driver-selected ECC path. On-host hardware ECC is explicitly invalid.
- Data and control access all share the same mapped region through address-line offsets.

## Risks

- `ts72xx_nand_attach_chip()` unconditionally assigns Hamming in the software ECC case after the unknown-algorithm check, so alternate software algorithms are not preserved.
- The driver assumes one child and one chip.
- Wait-ready is tied to bit 5 at the busy address-line window; board wiring must match that convention.
- The remove path puts `dev_fwnode(&pdev->dev)`, while probe also holds the child fwnode; fwnode ownership should be watched carefully if modified.

## Test/Build Signals

- Build requires raw NAND, MTD, OF/fwnode, platform device, and IO polling support.
- Runtime validation should cover command/address/data sequencing, timeout behavior, child-node validation, software ECC selection, partition registration, and remove cleanup.
- Useful failure signals are missing child node, NAND scan failures, MTD registration errors, and wait-ready timeout returns.
