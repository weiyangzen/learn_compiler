# Research: sources/linux/sound/soc/codecs/cs35l45-tables.c

## Purpose
`cs35l45-tables.c` contains CS35L45 static register data: an initialization patch, regmap defaults, readable/volatile register policies, I2C/SPI regmap configurations, and PLL reference-clock frequency lookup.

## Important APIs/Data Structures
- `cs35l45_patch` is applied by exported `cs35l45_apply_patch()`.
- `cs35l45_defaults` seeds regcache defaults for block enables, GPIOs, ASP routing, DSP rates/routing, amplifier controls, and IRQ masks.
- `cs35l45_readable_reg()` and `cs35l45_volatile_reg()` define regmap access/cache behavior across device, ASP, GPIO, IRQ, mailbox, and DSP memory ranges.
- Exported `cs35l45_i2c_regmap` and `cs35l45_spi_regmap` use 32-bit big-endian registers and values, with SPI adding 16 pad bits.
- `cs35l45_pll_refclk_freq` and exported `cs35l45_get_clk_freq_id()` map supported input frequencies to PLL register IDs.

## Control Flow
The file has table-driven flow. Bus probes consume the regmap configs to create regmaps. Core initialization calls `cs35l45_apply_patch()` to register the hardware patch. DAI sysclk setup calls `cs35l45_get_clk_freq_id()`, which rejects zero and then linearly searches the frequency table for a matching PLL config ID.

## Dependencies
It depends on Linux regmap/module APIs and local `cs35l45.h` register definitions. It exports symbols in namespace `SND_SOC_CS35L45` for use by the I2C/SPI wrappers and the core driver.

## Integration Points
`cs35l45-i2c.c` uses `cs35l45_i2c_regmap`; `cs35l45-spi.c` uses `cs35l45_spi_regmap`; `cs35l45.c` uses `cs35l45_apply_patch()` and `cs35l45_get_clk_freq_id()`. Regmap cache behavior defined here affects runtime suspend/resume, DSP firmware access, mailbox polling, and IRQ handling.

## Risks
Readable/volatile range mistakes can block legitimate register access or cause stale cached status for IRQ/mailbox/DSP memory. Defaults and patches program hardware-sensitive registers, so table churn has broad behavioral impact. The PLL lookup accepts only exact frequencies in the table, causing DAI sysclk setup to fail for unsupported or rounded rates.

## Test/Build Signals
Build signals include namespace exports resolving for bus/core modules. Runtime signals include patch application success, regmap access failures for missing readable ranges, and `-EINVAL` from unsupported clock frequencies. Tests should exercise I2C/SPI regmap creation, cache sync after suspend, patch registration, and representative PLL frequencies.
