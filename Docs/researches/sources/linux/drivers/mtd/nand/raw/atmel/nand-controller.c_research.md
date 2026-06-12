# Research: sources/linux/drivers/mtd/nand/raw/atmel/nand-controller.c

## Purpose
This file implements the raw NAND controller driver for Atmel/Microchip SoCs. It supports older SMC-based NAND wiring, newer HSMC/NFC-assisted NAND access, legacy device-tree bindings, multiple chip-selects, optional GPIO chip-select/read-busy/card-detect lines, optional DMA transfers, and optional on-host PMECC hardware ECC through `pmecc.c`.

## Important APIs and Data Structures
The central objects are `struct atmel_nand_controller`, `struct atmel_smc_nand_controller`, `struct atmel_hsmc_nand_controller`, `struct atmel_nand`, and `struct atmel_nand_cs`. Capability dispatch is encoded by `struct atmel_nand_controller_caps` and `struct atmel_nand_controller_ops`, allowing SMC, HSMC, and legacy variants to share scan/register/remove logic while varying probe, setup-interface, ECC, and operation execution.

The NAND core API is exposed through `struct nand_controller_ops atmel_nand_controller_ops`, with `attach_chip`, `setup_interface`, and `exec_op`. PMECC page callbacks install into `chip->ecc.read_page`, `write_page`, raw variants, and HSMC-optimized variants. HSMC command execution uses `struct atmel_nfc_op` as a small pending-operation descriptor for command bytes, address cycles, data direction, wait bits, and error flags.

## Control Flow
`atmel_nand_controller_probe()` obtains caps from platform ID or OF match data, adjusts caps for legacy bindings, and delegates to the selected ops probe. Generic initialization in `atmel_nand_controller_init()` initializes the NAND controller, stores drvdata, obtains PMECC, requests DMA if supported and not disabled by `avoiddma`, and, for non-legacy bindings, retrieves the parent SMC clock and syscon.

SMC probe allocates an `atmel_smc_nand_controller`, initializes EBICSA regmap wiring when present, then calls `atmel_nand_controller_add_nands()`. HSMC probe allocates the HSMC controller, initializes legacy or modern NFC resources, masks IRQs, registers `atmel_nfc_interrupt()`, enables NFC, then adds NAND chips.

NAND discovery either creates one legacy NAND or iterates child nodes. `atmel_nand_create()` maps resources, parses chip-select IDs, native/GPIO R/B, optional CS GPIOs, and card-detect GPIO. `atmel_nand_controller_add_nand()` skips absent SmartMedia cards, calls controller-specific `nand_init`, runs `nand_scan()`, registers the MTD device, and links the NAND into `nc->chips`.

Operation execution differs by controller. SMC directly writes command/address bytes to CLE/ALE offsets and moves data with PIO or DMA fallback. HSMC parses operations with `atmel_hsmc_op_parser`, composes NFC commands, waits by polling or interrupt, and uses SRAM-backed fast page access when native R/B is available.

## Dependencies
The file depends on Linux MTD raw NAND APIs, OF/platform APIs, GPIO descriptors, regmap/syscon, Atmel SMC/HSMC helpers, DMAEngine, genalloc SRAM pools, clocks, interrupts/completions, and `pmecc.h`. It also relies on SoC matrix/SFR definitions for EBICSA/NFD0 wiring.

## Integration Points
The driver registers as platform driver `atmel-nand-controller` with OF compatibles for at91rm9200, at91sam9260/9261/sam9g45, sama5d3, microchip sam9x60, and deprecated NAND bindings. It integrates with `pmecc.c` via exported PMECC user APIs, with MTD partition/device registration, with `nand_scan()`, and with power management by resetting PMECC and NAND chips on resume.

## Risks
The split between legacy and modern bindings is subtle and alters resource indexes, CS IDs, clocks, and NFC detection. Timing setup rejects DDR and EDO-like modes and contains workaround assumptions for specific timing constraints. DMA is opportunistic and falls back to CPU I/O, but only for valid direct buffers and long enough transfers. HSMC fast page callbacks require native R/B; GPIO or missing R/B falls back. PMECC raw/non-raw paths must remain balanced around enable/disable or the PMECC mutex can stay locked.

## Test and Build Signals
Build coverage requires `CONFIG_MTD_RAW_NAND`, platform OF support, and relevant Atmel/Microchip SoC symbols. Useful runtime signals include probe logs for PMECC, DMA channel selection, MCK/SMC lookup failures, NFC IRQ registration, `nand_scan()` failures, MTD registration, ECC correction counters, and timeout/error logs from NFC or PMECC transfers. Suspend/resume should show chips reset successfully without stale PMECC state.
