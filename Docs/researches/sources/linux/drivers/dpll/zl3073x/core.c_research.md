# Research: sources/linux/drivers/dpll/zl3073x/core.c

## Purpose
This file is the operational center of the ZL3073x driver. It defines regmap layout, register read/write helpers, raw hardware-register access, startup and shutdown sequencing, periodic monitoring, chip identification, and common probe logic shared by I2C and SPI frontends.

## Important APIs/Data Structures
Key exports are `zl3073x_regmap_config`, `zl3073x_read_u8/u16/u32/u48()`, `zl3073x_write_u8/u16/u32/u48()`, `zl3073x_poll_zero_u8()`, `zl3073x_mb_op()`, `zl3073x_read_hwreg()`, `zl3073x_write_hwreg()`, `zl3073x_update_hwreg()`, `zl3073x_write_hwreg_seq()`, `zl3073x_ref_phase_offsets_update()`, `zl3073x_dev_phase_avg_factor_set()`, `zl3073x_dev_start()`, `zl3073x_dev_stop()`, and `zl3073x_dev_probe()`. Important data include `zl3073x_chip_ids[]`, the regmap range config, and the shared `struct zl3073x_dev` state defined in `core.h`.

## Control Flow
Probe starts in `zl3073x_dev_probe()`: it reads chip identity, chooses variant metadata, initializes `clock_id`, `phase_avg_factor`, and the mailbox mutex, then delegates to `zl3073x_devm_dpll_init()` and `zl3073x_devlink_register()`. `zl3073x_devm_dpll_init()` allocates per-channel DPLL wrappers, starts a kthread worker, and calls `zl3073x_dev_start(true)`. Full start checks firmware readiness, fetches cached REF/SYNTH/OUT/CHAN state, enables phase-measurement hardware, registers every DPLL, performs initial fine phase adjustment, and queues periodic work. Periodic work refreshes reference and channel status, latches phase offsets and frequency measurements, updates FFO data, and asks each DPLL wrapper to detect/report changes.

## Dependencies
The file depends on regmap, devlink notification support, the per-block state modules (`ref`, `out`, `synth`, `chan`), DPLL wrapper logic from `dpll.c`, and register definitions from `regs.h`. The transport-specific probe files depend back on the exported regmap config and probe entry point.

## Integration Points
This file is the bridge between low-level bus access and higher-level Linux DPLL/devlink presentation. `i2c.c` and `spi.c` allocate `zl3073x_dev`, initialize `regmap`, and call `zl3073x_dev_probe()`. `flash.c` and `fw.c` rely on the raw register and HWREG helpers. `dpll.c` relies on startup sequencing, periodic work, and cached device state maintained here.

## Risks
The code is concurrency-sensitive: page-10+ mailbox windows must be serialized with `multiop_lock`, periodic work must not race teardown, and full-start versus flash/reload paths must keep hardware in a coherent mode. The regmap wrapper also enforces register-size and index checks; any incorrect `regs.h` encoding becomes a runtime access failure. One small implementation risk is that `zl3073x_write_hwreg_seq()` tests `seq->wait` rather than `seq[i].wait`, so later sequence entries with delays may not sleep as intended.

## Test/Build Signals
Successful bus probe, chip-ID recognition, DPLL registration, and devlink registration are the main build/runtime signals. Operational health shows up as absence of regmap read/write errors, successful mailbox polling, periodic change notifications, and correct startup refusal when firmware readiness is missing.
