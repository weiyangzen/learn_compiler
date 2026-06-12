# Research: sources/linux/drivers/mtd/nand/raw/cs553x_nand.c

## Purpose

This file implements a raw NAND controller driver for AMD CS5535/CS5536 companion chipsets on Geode systems. It discovers NAND chip-select BARs through CPU/chipset MSRs, supports MMIO NAND access, wires the modern raw NAND `exec_op` interface to simple command/address/data/wait operations, and configures the chipset's 1-bit hardware Hamming ECC engine.

## Important APIs/Data Structures

- `struct cs553x_nand_controller` embeds a `nand_controller`, a single `nand_chip`, and the MMIO mapping for one NAND chip select.
- `controllers[4]` tracks up to four CS553x NAND chip-select controllers.
- `cs553x_exec_op` implements the NAND operation executor, dispatching each instruction to `cs553x_exec_instr`.
- `cs553x_attach_chip` installs on-host 1-bit Hamming ECC callbacks when requested.
- `cs553x_init`, `cs553x_init_one`, and `cs553x_cleanup` are module-level lifecycle functions.

## Control Flow

Module initialization first verifies the CPU is a Geode GX/LX class system, then reads the DIVIL capability MSR to confirm CS5535/CS5536, and checks pin-function MSR state to ensure flash I/O is enabled instead of IDE. It loops over four flash BAR MSRs, and for each enabled NAND BAR calls `cs553x_init_one`. That function rejects PIO mode, allocates the controller, initializes the NAND controller ops, maps a 4 KiB MMIO window, enables flash-based BBT, creates an MTD name such as `cs553x_nand_cs0`, calls `nand_scan`, and records the controller. After discovery, `cs553x_init` registers MTD devices for all successfully scanned controllers.

At runtime, `cs553x_exec_op` deasserts CE, runs each NAND operation instruction, then reasserts CE. Command and address bytes are written by toggling CLE/ALE through `MM_NAND_CTL` and writing `MM_NAND_IO`, with busy polling on `MM_NAND_STS`. Data transfers use repeated MMIO copies from/to the data window in chunks up to 0x800 bytes. Wait-ready polls until the controller is not busy and flash ready is asserted.

## Dependencies

The driver depends on x86 MSR access, CPU vendor/model data, raw NAND/MTD APIs, MMIO mapping, polling helpers, and Hamming correction from the raw NAND software helpers. It only implements MMIO BAR mode; I/O-port BAR mode is explicitly not implemented.

## Integration Points

- Registers through `module_init`/`module_exit`, not PCI or platform driver tables.
- Discovers hardware through CS553x chipset MSRs instead of firmware nodes.
- Integrates with raw NAND through `nand_controller_ops.exec_op` and `attach_chip`.
- Registers each discovered chip select as an MTD device, using command-line partitioning via the MTD layer if configured externally.
- Sets `NAND_BBT_USE_FLASH` so bad-block tables can live on flash.

## Risks

- `cs553x_cleanup` dereferences `controllers[i]` before checking it, because it immediately forms `&controller->chip`; empty slots can therefore be unsafe during module exit.
- PIO/I/O BAR mode is not supported, so enabled non-MMIO BARs are skipped with `-ENXIO`.
- The init path registers MTD devices after scanning but does not check `mtd_device_register` return values per controller.
- Hardware discovery is tightly bound to legacy Geode CPU/chipset MSRs and will not work through generic firmware enumeration.
- ECC is only 1-bit Hamming per 256-byte step, limiting suitability for newer NAND devices.

## Test/Build Signals

- Build coverage requires x86 MSR support, raw NAND, MTD, and polling helpers.
- Discovery signals include Geode CPU match, CS5535/CS5536 capability value, flash pin mode enabled, enabled NAND BAR MSRs, successful MMIO mapping, NAND scan, and MTD registration.
- Runtime tests should exercise command/address cycles, data in/out larger than 0x800 bytes, ready polling, flash BBT behavior, and ECC calculation/correction callbacks.
- Failure messages identify unsupported PIO mode, failed MMIO mapping, missing hardware, and scan/register errors.
