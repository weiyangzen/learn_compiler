# Research: sources/linux/drivers/mmc/host/sdhci-of-aspeed-test.c

## Purpose

This file provides KUnit coverage for the ASPEED SDHCI phase-to-tap conversion helper that is compiled from `sdhci-of-aspeed.c` when `CONFIG_MMC_SDHCI_OF_ASPEED_TEST` is enabled. It validates the arithmetic used to convert requested clock phase degrees into delay tap values and inverted-clock flags.

## Important APIs and Data Structures

- `aspeed_sdhci_phase_ddr52()` tests conversion at 52 MHz.
- `aspeed_sdhci_phase_hs200()` tests conversion at 200 MHz.
- `aspeed_sdhci_test_cases` lists both KUnit cases.
- `aspeed_sdhci_test_suite` registers the suite as `sdhci-of-aspeed`.
- The tests directly call `aspeed_sdhci_phase_to_tap()` and compare against `ASPEED_SDHCI_TAP_PARAM_INVERT_CLK` plus tap values.

## Control Flow

Each test sets a fixed clock rate, invokes `aspeed_sdhci_phase_to_tap(NULL, rate, phase)` over selected low, boundary, saturated, and inverted phase angles, and asserts exact integer results with `KUNIT_EXPECT_EQ()`. The suite is registered through `kunit_test_suite()`.

## Dependencies

The file includes only `<kunit/test.h>` but depends on being included by `sdhci-of-aspeed.c`, which provides the static helper and constants under test. It is not a standalone compilation unit in normal use.

## Integration Points

`sdhci-of-aspeed.c` includes this file under `#if defined(CONFIG_MMC_SDHCI_OF_ASPEED_TEST)`. The tests therefore exercise private static implementation details without exporting the helper. The suite name matches the driver, making it discoverable in KUnit output.

## Risks

The tests use `NULL` for `struct device *`, relying on the helper's debug logging path tolerating a null device pointer. The assertions lock in exact truncation and clamping behavior; changes to tap delay constants or rounding policy require test updates. Coverage focuses on two rates and does not validate the register programming wrappers that consume the tap values.

## Test and Build Signals

This file is itself the test signal. A KUnit-enabled build with `CONFIG_MMC_SDHCI_OF_ASPEED_TEST` should compile the included test and report suite `sdhci-of-aspeed` with two passing cases. Failures indicate changed phase conversion arithmetic, invert-clock handling at 180 degrees and above, or tap clamping boundaries.
