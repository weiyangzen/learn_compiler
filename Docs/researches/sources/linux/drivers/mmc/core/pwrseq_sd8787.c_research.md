# Research: sources/linux/drivers/mmc/core/pwrseq_sd8787.c

## Purpose
`pwrseq_sd8787.c` implements chip-specific power sequencing for Marvell SD8787 BT/WiFi and WILC1000 SDIO devices using reset and powerdown GPIOs. It adapts the generic MMC power-sequence provider interface to the timing/order requirements of these chips.

## Important APIs and Data Structures
- `struct mmc_pwrseq_sd8787` embeds `struct mmc_pwrseq` plus `reset_gpio` and `pwrdn_gpio`.
- Two `struct mmc_pwrseq_ops` tables exist: SD8787 and WILC1000 variants.
- `mmc_pwrseq_sd8787_of_match[]` maps `"mmc-pwrseq-sd8787"` and `"mmc-pwrseq-wilc1000"` to the proper ops table.
- `struct platform_driver mmc_pwrseq_sd8787_driver` owns probe/remove.

## Control Flow
- Probe allocates state, OF-matches the device, requests `powerdown` and `reset` GPIOs as initially low, assigns the matched ops table, stores driver data, and registers the provider.
- SD8787 pre-power asserts reset, waits 300 ms, then asserts powerdown; power-off deasserts powerdown and reset.
- WILC1000 pre-power treats `powerdown` as CHIP_EN and `reset` as RESETN: enable chip, wait 5 ms, then release reset. Power-off reverses reset then chip enable.
- Remove unregisters the provider from the global power-sequence list.

## Dependencies
- Depends on GPIO consumer APIs, OF matching, platform driver framework, delays, and `pwrseq.h`.
- Expects device tree properties named `powerdown-gpios` and `reset-gpios`.

## Integration Points
- Hosts reference this provider through `mmc-pwrseq`; `pwrseq.c` then stores it in `host->pwrseq`.
- Generic MMC power-up/down flows call the provider's `pre_power_on` and `power_off` hooks.
- SDIO device initialization depends on correct sequencing before card enumeration.

## Risks
- The two compatible strings use the same data structure but different semantic ordering; wrong compatible selection can hold the chip in reset or powerdown.
- Required GPIOs are not optional; missing GPIO descriptions abort probe.
- Long sleeps in pre-power sequencing affect card-detection latency.

## Test and Build Signals
- Build requires OF, GPIO consumer, platform driver, and module support.
- Runtime validation is successful provider probe and host allocation, followed by SDIO card enumeration.
- Failure signals include `devm_gpiod_get()` errors and repeated host/card probe deferrals if the provider has not registered.
