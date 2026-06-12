# Research: sources/linux/drivers/mmc/host/sdhci-of-aspeed.c

## Purpose

This file implements ASPEED SD/SDIO/SDHCI support. It has a parent SD controller driver that owns shared registers and creates child SDHCI platform devices, plus a child SDHCI driver that handles slot-specific clocking, phase taps, capability mirrors, card-detect polarity, and bus-width programming.

## Important APIs and Data Structures

- `struct aspeed_sdc` stores the parent clock, resource, spinlock, and shared register base.
- `struct aspeed_sdhci` stores child slot state: platform data, parent pointer, 8-bit width mask, parsed phase map, and slot phase descriptor.
- `struct aspeed_sdhci_pdata` selects clock divider start and optional phase descriptors for AST2400/2500 versus AST2600.
- `struct aspeed_sdhci_phase_desc` maps slot input/output tap fields in `ASPEED_SDC_PHASE`.
- `aspeed_sdhci_ops` overrides readl, clock, max clock, bus width, timeout clock, reset, and UHS signaling.

## Control Flow

The parent `aspeed_sdc_probe()` allocates shared state, deasserts optional reset, enables the parent clock, maps the controller registers, stores driver data, and creates child platform devices for available OF child nodes. Parent remove disables the shared clock.

The child `aspeed_sdhci_probe()` selects match data, initializes an SDHCI platform host, retrieves parent state, calculates slot index from the child resource offset, assigns phase descriptors and 8-bit width mask, reads SDHCI OF properties, mirrors 1.8 V and SDR104 capability bits into shared slot registers based on DT properties, enables the child clock, parses MMC properties and clock phases, and calls `sdhci_add_host()`.

Clock programming disables SDHCI clock control, chooses a one-hot divider from the parent clock rate, applies phase taps for the current timing mode, and calls `sdhci_enable_clk()`. Phase conversion maps degrees to picosecond tap delays, folds phases >=180 degrees into an inverted-clock flag, and clamps to the supported tap range.

Bus-width changes update shared 8-bit mode bits under the parent spinlock, then update SDHCI 4-bit control. Reads of `SDHCI_PRESENT_STATE` optionally invert card-present when `MMC_CAP2_CD_ACTIVE_HIGH` is set.

## Dependencies

The file depends on clock, reset, OF platform device creation, MMIO helpers, spinlocks, MMC DT parsing, `mmc_of_parse_clk_phase()`, and SDHCI platform helpers. It optionally includes `sdhci-of-aspeed-test.c` for KUnit tests.

## Integration Points

Parent compatibles are `aspeed,ast2400-sd-controller`, `aspeed,ast2500-sd-controller`, and `aspeed,ast2600-sd-controller`. Child compatibles are `aspeed,ast2400-sdhci`, `aspeed,ast2500-sdhci`, and `aspeed,ast2600-sdhci`. DT child resource offsets determine slot 0 or slot 1. Properties `mmc-hs200-1_8v` and `sd-uhs-sdr104` update mirrored capabilities; standard MMC clock phase properties feed tap configuration.

## Risks

Slot detection depends on child MMIO resources being 0x100-aligned relative to the parent resource. Shared register writes require correct parent driver data and spinlock discipline. Clock divider selection uses one-hot-compatible behavior and may overshoot/undershoot requested clocks depending on parent rate. Phase tap constants are based on measured delay and may be board-sensitive. Child device creation failures in parent probe jump to clock cleanup but already-created children are not explicitly unwound in this file.

## Test and Build Signals

The optional KUnit file validates `aspeed_sdhci_phase_to_tap()` for DDR52 and HS200 rates. Build coverage should include both normal and `CONFIG_MMC_SDHCI_OF_ASPEED_TEST` configurations. Runtime signals include configured slot logs, unsupported phase-control logs for out-of-range slots, and errors for missing clocks, reset, or child creation.
