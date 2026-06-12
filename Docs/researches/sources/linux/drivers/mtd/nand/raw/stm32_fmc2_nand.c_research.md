# Research: sources/linux/drivers/mtd/nand/raw/stm32_fmc2_nand.c

## Purpose

`stm32_fmc2_nand.c` implements the STMicroelectronics STM32 FMC2 NAND flash controller. It supports one NAND chip with multiple chip-enable lines, direct `exec_op` access for generic raw NAND operations, and page-level ECC paths using either polling or the FMC2 sequencer with DMA.

## Important APIs/Data Structures

- `struct stm32_fmc2_nfc` is the controller object: raw NAND controller, one `stm32_fmc2_nand`, device/regmap resources, per-CS data/command/address windows, clock, IRQ state, DMA channels, scatterlists, ECC status buffer, completions, and selected CS.
- `struct stm32_fmc2_nand` stores the `nand_chip`, optional write-protect GPIO, timing register values, and the list of assigned chip-selects.
- `stm32_fmc2_nfc_controller_ops` provides `attach_chip`, `exec_op`, and `setup_interface`.
- ECC supports Hamming strength 1, BCH4, and BCH8 over 512-byte steps. `NAND_ECC_CAPS_SINGLE()` advertises those capabilities to `nand_ecc_choose_conf()`.
- OOB layout reserves the first two OOB bytes for bad-block markers, places all ECC bytes after them, and exposes the remaining OOB bytes as free.

## Control Flow

Probe allocates the controller, resolves SoC data, validates exactly one NAND child, maps per-CS data/cmd/addr resources, requests the IRQ, enables the FMC2 clock, optionally resets hardware, requests `tx`, `rx`, and `ecc` DMA channels, initializes FMC2 registers, disables write protect, scans the NAND, and registers the MTD device.

Generic NAND operations go through `stm32_fmc2_nfc_exec_op()`, which selects the target CS, writes command/address cycles through dedicated memory windows, transfers data with aligned relaxed IO accessors, and waits for R/B# through FMC2 status registers.

`attach_chip` requires on-host ECC, fills defaults when DT omitted them, chooses a valid ECC configuration, rejects pages needing more than `FMC2_MAX_SG` sectors, sets `NAND_BBT_NO_OOB` when flash BBT is used, configures callbacks, installs OOB layout, and writes controller ECC/bus-width setup.

Without DMA, page reads use regular NAND column operations per 512-byte sector, hardware ECC calculate/correct callbacks, and erased-page checks. With all DMA channels present, sequencer callbacks program the FMC2 command sequence registers, run DMA for data and ECC status, and correct from the sequencer status map.

## Dependencies

- Raw NAND, MTD, OF, platform driver, GPIO descriptor, reset, clock, regmap, DMAEngine, scatterlist, and PM infrastructure.
- Parent FMC2/EBI regmap conventions: MP1 can be represented either by an EBI parent or a standalone NFC node; MP25 supports four chip-selects.
- Device tree compatibles: `st,stm32mp15-fmc2`, `st,stm32mp1-fmc2-nfc`, and `st,stm32mp25-fmc2-nfc`.

## Integration Points

- The controller registers with raw NAND through `nand_controller_init()` and per-chip `nand_scan(chip, nand->ncs)`.
- `setup_interface` converts SDR timings into FMC2 PCR/PMEM/PATT timing fields and applies them per selected chip.
- DMA availability changes page callbacks but not the external MTD API.
- Suspend disables the clock, enables write protect, and selects sleep pinctrl; resume reinitializes the controller, disables write protect, and resets each assigned CS.

## Risks

- The driver supports only one NAND chip child, although that child may list several chip-selects.
- On-host ECC is mandatory; other ECC engine types fail attach.
- Sequencer mode depends on all three DMA channels. Partial DMA availability falls back to polling mode.
- BCH status handling depends on completion interrupts and a fixed five-register status layout per sector.
- OOB layout assumes two bad-block marker bytes and continuous ECC storage after them; existing images with different layouts are not compatible.
- Resource indexing differs when the NFC is the common device versus a child of an FMC2 EBI parent.

## Test/Build Signals

- Build requires STM32 FMC2 dependencies, raw NAND, MTD, regmap, DMAEngine, GPIO, reset, clock, and PM support.
- Tests should cover DT validation, multi-CS selection, SDR timing setup, direct `exec_op` reads/writes, Hamming and BCH ECC correction/failure paths, DMA sequencer read/write/raw paths, OOB layout queries, write-protect GPIO handling, suspend/resume, and cleanup after registration failure.
- Runtime logs to watch include invalid ECC settings, unsupported page size, DMA request warnings, sequencer/BCH/DMA timeouts, and clock/reset failures.
