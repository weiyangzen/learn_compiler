# Research: sources/linux/drivers/mtd/nand/raw/fsl_upm.c

## Purpose
This driver adapts NAND chips connected through a Freescale LocalBus User-Programmable Machine to the raw NAND `exec_op` interface. It uses UPM patterns for command and address cycles, memory-mapped byte accesses for data cycles, optional GPIO ready/busy lines, and software Hamming ECC by default.

## Important APIs/Data Structures
- `struct fsl_upm_nand`: controller state containing `nand_controller`, one `nand_chip`, discovered `fsl_upm`, command/address pattern offsets, mapped I/O base, per-chip ready GPIOs, and per-chip address-line offsets.
- `fun_chip_init()`: sets ECC defaults, binds the flash child node, scans NAND targets, and registers the MTD device.
- `func_exec_instr()` and `fun_exec_op()`: implement NAND command, address, data-in, data-out, and wait-ready instructions.
- `fun_ops`: controller ops table exposing `exec_op`.

## Control Flow
Probe maps the platform memory resource, finds the UPM instance for the resource base, reads `fsl,upm-addr-offset`, `fsl,upm-cmd-offset`, and optional `fsl,upm-addr-line-cs-offsets`, acquires optional indexed ready/busy GPIOs, initializes the NAND controller, then scans and registers the single flash child. Runtime operations set `mchip_number` from `op->cs`, run UPM command/address patterns with the proper MAR value, transfer data through `in_8()`/`out_8()`, and wait using either `nand_gpio_waitrdy()` or `nand_soft_waitrdy()`. Remove unregisters the MTD device and calls `nand_cleanup()`.

## Dependencies
- Freescale LocalBus UPM helpers from `<asm/fsl_lbc.h>`.
- Raw NAND operation parser objects, MTD registration, OF child nodes, platform resources, I/O accessors, and GPIO descriptors.

## Integration Points
- OF compatible string is `fsl,upm-nand`.
- Requires one flash child node below the UPM NAND node for `nand_set_flash_node()`.
- Integrates with generic NAND target count through `nand_scan(&chip, mchip_count)`.
- Ready/busy can be per chip-select through indexed unnamed GPIO descriptors.

## Risks
- Only byte-wide data transfers are implemented; no 16-bit path appears in this file.
- Incorrect UPM pattern offsets or multi-chip address offsets will produce invalid command/address cycles.
- The code rejects `mchip_count >= NAND_MAX_CHIPS`, which excludes an array exactly equal to the maximum despite the arrays being sized that way.
- Without ready GPIOs, wait timing depends on the generic soft wait path.
- Only the first child flash node is used.

## Test/Build Signals
- Build depends on Freescale LocalBus support and raw NAND APIs.
- Runtime validation should cover DT parsing, multi-chip `op->cs` selection, command/address pattern execution, GPIO and soft wait paths, data read/write loops, and clean removal.
