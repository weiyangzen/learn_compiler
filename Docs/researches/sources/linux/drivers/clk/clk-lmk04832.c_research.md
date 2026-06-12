# Research: sources/linux/drivers/clk/clk-lmk04832.c

## Purpose
Implements a full-featured clock provider for the TI LMK04832 jitter-cleaner/clock-distribution chip. It models the internal PLL2 VCO, SYSREF clock path, paired device clocks, and up to fourteen output clocks, all controlled over SPI through regmap.

## Important APIs/data structures
- `struct lmk04832`: central device state containing regmap, parent `oscin`, internal `vco` and `sclk` clocks, per-channel `dclk`/`clkout` objects, DT-configured SYSREF parameters, and provider data.
- `struct lmk04832_device_info`: chip identity and VCO operating ranges.
- `struct lmk_dclk` and `struct lmk_clkout`: internal paired divider clocks and final output clocks.
- Clock ops:
  `lmk04832_vco_ops`, `lmk04832_sclk_ops`, `lmk04832_dclk_ops`, `lmk04832_clkout_ops`.
- Regmap policy:
  `lmk04832_regmap_rd_regs()`, `lmk04832_regmap_wr_regs()`, and `regmap_config`.

## Control flow
- `lmk04832_probe()` acquires the external `oscin` clock, optional reset GPIO, DT properties for VCO/SYSREF behavior, per-child output formatting data, and initializes SPI regmap.
- Probe resets the device, optionally switches to 4-wire SPI readback mode via `lmk04832_set_spi_rdbk()`, reads product ID/mask revision, then registers clocks in dependency order:
  VCO, optional VCO rate programming, SCLK/SYSREF, then every CLKOUT channel.
- VCO path:
  `determine_rate` validates requested frequency against chip-specific VCO0/VCO1 ranges and computes integer PLL2 parameters;
  `set_rate` programs VCO mux, R/P/N fields in the required order;
  `prepare`/`unprepare` power PLL2/VCO domains on and off.
- SCLK path models the SYSREF divider and executes `lmk04832_sclk_sync_sequence()` after changes to satisfy datasheet synchronization requirements.
- DCLK path represents one divider shared by each even/odd output pair; divider programming also may require a special pre-programming sequence for divide-by-2/3 before running the SYNC sequence.
- CLKOUT path gates outputs, chooses between DCLK and SCLK as parent, and restores the configured electrical format on prepare.
- Provider publication uses `devm_of_clk_add_hw_provider()` with a onecell array of output clocks.

## Dependencies
- SPI subsystem and regmap-over-SPI.
- Common clock framework.
- GPIO consumer API for reset.
- DT child-node parsing and clock-output naming.
- Math helpers such as `gcd()`, `ilog2()`, and bitfield macros.

## Integration points
- Exposes output clocks to DT consumers while internally chaining them through VCO, SCLK, and DCLK clocks.
- Uses the common clock framework's parent-rate propagation flags so downstream `clk_set_rate()` calls can travel back into PLL2 and SYSREF divider programming.
- DT child nodes configure output format and whether a given output sources SYSREF instead of the paired DCLK.

## Risks
- This file encodes many datasheet sequencing rules directly; small mistakes can break sync-sensitive JESD204B timing.
- Several operations run multi-register update sequences with no top-level transactional rollback.
- Error handling is good but not perfect; some intermediate `regmap_update_bits()` calls in initialization paths ignore returned values.
- The file is large and stateful, and there is at least one visible duplicated or suspicious line in the extracted source, so maintenance requires careful review.

## Test/build signals
- Module SPI driver with explicit device-ID and OF tables.
- No dedicated tests in this subset; strongest validation signal is the detailed, datasheet-driven sequencing embedded in the implementation.
