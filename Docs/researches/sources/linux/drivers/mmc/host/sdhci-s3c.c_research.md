# Research: sources/linux/drivers/mmc/host/sdhci-s3c.c

## Purpose
Samsung S3C/Exynos HSMMC SDHCI glue driver. It manages multiple bus clock sources, Samsung-specific control registers, platform-data and device-tree card-detect configuration, capability quirks, runtime PM, and Exynos CMU-style clock programming.

## Important APIs/Data Structures
- `struct sdhci_s3c` stores the SDHCI host, platform data, current clock source, I/O clock, up to four bus clocks, cached rates, and divider mode.
- `struct sdhci_s3c_drv_data` supplies variant quirks, no-divider mode, and ops.
- `sdhci_s3c_set_clock()` chooses the best bus clock source and programs Samsung control registers before generic SDHCI clock setup.
- `sdhci_cmu_set_clock()` supports no-divider/CMU variants by setting the selected bus clock rate and waiting for internal clock stability.
- `sdhci_s3c_parse_dt()` converts OF bus-width and card-detect properties into `s3c_sdhci_platdata`.
- PM hooks implement system and runtime suspend/resume.

## Control Flow
Probe validates platform data or OF, allocates an `sdhci_host` with Samsung private state, parses platform data, enables the `hsmmc` I/O clock, discovers available `mmc_busclk.N` sources, maps registers, optionally configures GPIOs, installs variant ops/quirks, applies MMC capabilities, enables runtime PM, parses MMC OF data, and registers the host. Clock changes evaluate all available bus clocks, enable the best source, disable the previous one, program control registers, and call the generic clock path. Runtime suspend disables the active bus clock and I/O clock after suspending SDHCI; resume reverses that order.

## Dependencies
- Uses Samsung platform data from `linux/platform_data/mmc-sdhci-s3c.h`.
- Depends on Linux clock, OF, runtime PM, MMIO, MMC host, and SDHCI core APIs.
- Device-tree variants are selected through `samsung,s3c6410-sdhci` and `samsung,exynos4210-sdhci`.

## Integration Points
- Registered as platform driver `s3c-sdhci` with both platform-device IDs and OF matching.
- Board/platform code can provide `cfg_gpio`, card-detect type, max width, quirks, caps, and PM caps.
- Exynos OF match data selects CMU/no-divider ops.
- SDHCI core integration occurs through variant `sdhci_ops` tables and host quirk/capability flags.

## Risks
- Clock-source selection is central; incorrect rates or missing bus clocks prevent probe or produce wrong SD clock frequency.
- The driver keeps or disables `clk_io` differently depending on PM config and card-detect type.
- Many quirks are always set, so removing one can expose old silicon issues such as DMA overruns, busy IRQ problems, or ADMA zero-length descriptor bugs.
- DT and legacy platform-data paths must stay behaviorally aligned for card detect and bus width.

## Test/Build Signals
- Build signals include platform-data and OF configurations, plus optional `CONFIG_MMC_SDHCI_S3C_DMA`.
- Runtime tests should verify bus-clock selection, min/max clock reporting, card detect modes, 4-bit/8-bit capability exposure, command/data transfer after runtime suspend/resume, and Exynos CMU clock-rate changes.
- Probe logs for discovered `mmc_busclk.N` sources are useful sanity checks.
