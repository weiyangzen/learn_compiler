# Research: sources/linux/include/linux/mmc/card.h

## Purpose
This header defines the MMC/SD/SDIO card-side state seen by the MMC core, host drivers, block layer, and SDIO function drivers. It stores parsed card registers, capabilities, quirks, partitions, and per-card runtime state.

## Important APIs/data structures
- `struct mmc_cid`, `struct mmc_csd`, and `struct mmc_ext_csd` hold parsed MMC identity, capacity, timing, erase, power, cache, command queue, firmware, and life-time information.
- `struct sd_scr`, `struct sd_ssr`, `struct sd_switch_caps`, `struct sd_ext_reg`, and `struct sd_uhs2_config` hold SD-specific bus, erase, switch, extension, and UHS-II configuration state.
- `struct sdio_cccr` and `struct sdio_cis` hold SDIO common control and tuple-derived information.
- `struct mmc_part` describes eMMC physical partitions including boot, GP, and RPMB areas.
- `struct mmc_card` is the aggregate card object, including host pointer, device object, OCR/RCA/type/state, quirks, raw and decoded registers, SDIO function list, selected bus speed, debugfs root, partitions, and completion workqueue.
- Helpers include `mmc_large_sector()`, `mmc_card_enable_async_irq()`, `mmc_card_is_blockaddr()`, and type tests such as `mmc_card_mmc()`.

## Control flow
During card discovery, raw registers are read into `raw_*` arrays and decoded into the typed structures. The core and host negotiation paths use these fields to choose timing, bus width, voltage, erase behavior, command queue, and UHS-II settings. SDIO enumeration fills common card data and creates `sdio_func` devices. Block and partition setup use `mmc_part` and erase/capacity fields.

## Dependencies
The header includes device model and module device table definitions, and forward-declares `mmc_host`, `sdio_func`, `sdio_func_tuple`, and `mmc_queue_req`. It relies on integer and sector types from included kernel headers.

## Integration points
`struct mmc_card` is shared by MMC core initialization, SD and eMMC block support, SDIO bus enumeration, host tuning, debugfs, and power-management decisions. Card quirks provide integration for known broken devices by altering core behavior without scattering vendor-specific checks.

## Risks
Register decoding and unit conversions are error-prone: fields mix sectors, bytes, KB, milliseconds, 10 ms, and 100 ns units. Quirk bits affect correctness for erase, cache flush, HPI, tuning, command queue, and SDIO IRQ behavior. Extending `struct mmc_card` requires care because many subsystems read it directly.

## Test/build signals
Useful signals include builds with MMC, SDIO, UHS, command queue, and debugfs support. Runtime coverage should include eMMC, SD, SDIO-only, SD combo, large-sector cards, partition enumeration, erase/trim/discard, cache flush, HPI, CQE, and quirked devices.
