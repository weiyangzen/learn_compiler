# Research: sources/linux/drivers/mmc/core/mmc.c

## Purpose
`mmc.c` is the core eMMC/MMC card attach, identification, mode-selection, power-management, reset, cache, and removal implementation. It turns low-level MMC command helpers into a complete `mmc_bus_ops` implementation and is the main integration point between card register decoding, host capabilities, EXT_CSD features, runtime/system PM, and block-device exposure.

## Important APIs and Data Structures
- Public entry points are `mmc_attach_mmc()`, `mmc_hs200_to_hs400()`, and `mmc_hs400_to_hs200()`.
- `static const struct mmc_bus_ops mmc_ops` supplies `.remove`, `.detect`, `.suspend`, `.resume`, `.runtime_suspend`, `.runtime_resume`, `.alive`, `.shutdown`, `.hw_reset`, `.cache_enabled`, `.flush_cache`, and `.handle_undervoltage`.
- `enum mmc_poweroff_type` differentiates suspend, shutdown, undervoltage, and unbind power-off behavior.
- It populates fields in `struct mmc_card`, especially `card->cid`, `card->csd`, `card->ext_csd`, partition metadata, erase/write-protect sizes, power-off notification state, cache state, command-queue state, and card type flags.
- Sysfs attributes are declared through `MMC_DEV_ATTR()` and custom `fwrev`/`dsr` show functions, then attached through `mmc_type.groups`.

## Control Flow
- Attach starts in `mmc_attach_mmc()`: put the bus into open-drain mode, send CMD1, attach `mmc_ops`, select OCR voltage, call `mmc_init_card()`, release the host, and publish the card with `mmc_add_card()`.
- `mmc_init_card()` performs the full initialization sequence: reset to idle, negotiate OCR, enable SPI CRC when needed, fetch CID/CSD, allocate or verify the card, set RCA, select the card, read and decode EXT_CSD, set erase and write-protect geometry, return to the user partition, enable power-off notification, select high-speed/HS200/HS400/DDR timing, tune when required, select power class, enable HPI/cache/CMDQ/CQE or host software queue, and finally assign `host->card`.
- Register decode is layered: `mmc_decode_csd()` and `mmc_decode_cid()` decode raw R2 responses; `mmc_read_ext_csd()` calls `mmc_get_ext_csd()` and `mmc_decode_ext_csd()`; EXT_CSD decoding also applies `mmc_ext_csd_fixups`, creates boot/RPMB/GP partitions, derives feature support, and adjusts manufacturing dates for newer revisions.
- Timing selection first computes available card types with `mmc_select_card_type()`, then attempts HS400 enhanced strobe, HS200, HS, DDR, and plain bus-width paths according to host/card capability bits.
- PM paths funnel through `_mmc_suspend()` and `_mmc_resume()`. Suspend flushes cache unless undervoltage, sends power-off notification/sleep/deselect, powers off the host, and marks the card suspended. Resume powers up and re-runs `mmc_init_card()` against the old CID.
- Reset uses hardware reset if supported and enabled in EXT_CSD; otherwise it power-cycles the host and calls `mmc_pwrseq_reset()`, then reinitializes the same card.
- Undervoltage handling calls `_mmc_suspend(..., MMC_POWEROFF_UNDERVOLTAGE)` without cache flush and marks the card removed to block later I/O.

## Dependencies
- Uses command helpers from `mmc_ops.h`, SD helpers from `sd_ops.h`, power sequencing from `pwrseq.h`, and quirk tables from `quirks.h`.
- Depends on Linux MMC core types and helpers from `<linux/mmc/host.h>`, `<linux/mmc/card.h>`, `<linux/mmc/mmc.h>`, plus PM runtime, sysfs, device tree, and randomness APIs.
- Relies on host callbacks such as `init_card`, `execute_hs400_tuning`, `prepare_hs400_tuning`, `hs400_*`, `card_busy`, `card_hw_reset`, and CQE callbacks.

## Integration Points
- `mmc_attach_bus(host, &mmc_ops)` makes this file the bus implementation for MMC cards.
- The block layer consumes the initialized `host->card`, card partitions, erase geometry, cache flags, and command queue state.
- Regulator undervoltage work eventually reaches `mmc_ops.handle_undervoltage`.
- Power sequencing participates in fallback reset through `mmc_pwrseq_reset()`.
- Sysfs exposes card identity, EXT_CSD-derived lifetime/endurance fields, erase sizes, RPMB/enhanced area details, OCR/RCA, and CMDQ status.

## Risks
- Initialization ordering is fragile: signal voltage, bus width, timing, tuning, and power class changes must match eMMC requirements and host callbacks.
- Several command-switch errors are tolerated only for `-EBADMSG`; changing these paths can turn recoverable cards into attach failures.
- Cache flush, power-off notification, and undervoltage paths protect data integrity, so regressions can cause silent corruption.
- EXT_CSD parsing has revision-specific semantics, partition side effects, date adjustments, and vendor quirks; incorrect gating can expose wrong capacity/features.
- CMDQ/CQE enablement is tied to later block and test behavior; a mismatch can leave the host/card queue state inconsistent.

## Test and Build Signals
- Build coverage requires MMC core, block, PM, sysfs, OF, and host-controller configurations.
- Runtime signals include successful `mmc_attach_mmc()` attach logs, sysfs attributes under the card device, suspend/resume/shutdown behavior, and high-speed tuning success.
- Relevant stress paths are HS200/HS400/HS400ES mode switches, cache flush after writes, CMDQ/CQE enable/disable, hardware reset recovery, and regulator undervoltage notification.
