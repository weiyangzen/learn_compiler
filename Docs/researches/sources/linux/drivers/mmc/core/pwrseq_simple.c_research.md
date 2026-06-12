# Research: sources/linux/drivers/mmc/core/pwrseq_simple.c

## Purpose
`pwrseq_simple.c` implements a general-purpose MMC power-sequence provider for boards that need an external clock, reset GPIOs or reset-controller line, and configurable power-on/power-off delays around card power transitions.

## Important APIs and Data Structures
- `struct mmc_pwrseq_simple` embeds `struct mmc_pwrseq` and stores `clk_enabled`, `post_power_on_delay_ms`, `power_off_delay_us`, `ext_clk`, `reset_gpios`, and `reset_ctrl`.
- `mmc_pwrseq_simple_ops` implements `pre_power_on`, `post_power_on`, and `power_off`.
- OF match table supports `compatible = "mmc-pwrseq-simple"`.
- The module registers a platform driver named `pwrseq_simple`.

## Control Flow
- Probe allocates state, obtains optional `ext_clock`, optionally obtains a shared reset controller for a single reset phandle, otherwise falls back to a reset GPIO array, reads delay properties, initializes the provider, and registers it.
- `pre_power_on` enables the external clock if needed, then asserts reset through the reset controller or reset GPIOs.
- `post_power_on` releases reset and applies `post-power-on-delay-ms`.
- `power_off` asserts reset, applies `power-off-delay-us`, and disables the external clock when it was enabled.
- Multi-GPIO writes allocate a bitmap, fill or clear all values, and call `gpiod_multi_set_value_cansleep()`.

## Dependencies
- Depends on clock, reset-controller, GPIO array, device property, OF, delays, platform driver, and `pwrseq.h` APIs.
- Expects optional device tree properties such as `clocks`/`ext_clock`, `reset-gpios`, `post-power-on-delay-ms`, and `power-off-delay-us`.

## Integration Points
- Hosts reference the provider through `mmc-pwrseq` and call hooks during generic MMC power transitions.
- Clock and reset-controller frameworks provide board-specific resources without host-driver-specific code.
- This provider is a common fallback for SDIO modules that need reset release after VMMC/VQMMC are stable.

## Risks
- Reset-controller use is selected only for exactly one reset GPIO phandle count; board descriptions with multiple resets use GPIO fallback.
- GPIO bitmap allocation failure silently skips setting reset GPIOs for that operation.
- Incorrect delay properties can create intermittent enumeration failures.
- Clock enable state is tracked locally; callback ordering must remain paired to avoid unbalanced clock operations.

## Test and Build Signals
- Build requires clock, reset, GPIO, OF/property, and module support.
- Runtime validation includes provider probe, host allocation, clock enable/disable balance, and expected reset line transitions on power cycle.
- Device enumeration failures after power-on often point to reset polarity, clock, or delay-property issues.
