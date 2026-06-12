# Research: sources/linux/drivers/media/dvb-frontends/dvb-pll.c

## Purpose
`dvb-pll.c` is a shared tuner helper for simple DVB PLL chips. It maps board-selected PLL IDs to descriptor tables, computes four-byte PLL programming buffers from the frontend frequency/bandwidth cache, and attaches those operations to `struct dvb_frontend::ops.tuner_ops`.

## Important APIs/Data Structures
The central private state is `struct dvb_pll_priv`, which stores an IDA slot, I2C address/adapter, selected `struct dvb_pll_desc`, and cached frequency/bandwidth. `struct dvb_pll_desc` describes min/max frequency, IF frequency, optional init/sleep byte arrays, optional descriptor-specific `set()` adjustment callback, and frequency-range entries with limit, step size, config, and control bytes. Public entry points are `dvb_pll_attach()` and the I2C driver's `dvb_pll_probe()`/`dvb_pll_remove()`.

## Control Flow
Attach allocates a one-byte probe buffer and an IDA number, applies the debug `id[]` override when present, validates the descriptor ID with `BUG_ON`, optionally probes the I2C device through the frontend gate, allocates private state, copies `dvb_pll_tuner_ops`, fills tuner name/range metadata, and installs `fe->tuner_priv`. Tuning enters `dvb_pll_set_params()`, calls `dvb_pll_configure()` to choose the first descriptor entry whose limit covers the requested frequency, computes the divisor from requested frequency plus IF, applies descriptor-specific bandwidth/filter callbacks, writes the four bytes over I2C, and caches the actual frequency. Init and sleep send descriptor-provided byte arrays. The I2C probe path calls the same attach helper but suppresses `tuner_ops.release` so module-managed removal releases state exactly once.

## Dependencies
This file depends on Linux I2C, module/IDA/slab support, DVB frontend types, and descriptor IDs from `dvb-pll.h`. It assumes frequency units supplied through `dtv_property_cache` match descriptor tables, which mix Hz and kHz-style satellite entries.

## Integration Points
Legacy board drivers call `dvb_pll_attach()` directly. Modern I2C instantiation uses `dvb_pll_id[]` names and platform data containing `struct dvb_pll_config` with a frontend pointer. It integrates with parent demodulators via optional `fe->ops.i2c_gate_ctrl`.

## Risks
Invalid descriptor IDs trigger `BUG_ON`, so caller validation is critical. `dvb_pll_release()` does not free the IDA slot on the legacy detach path, while I2C remove does; changes around lifetime need care. Several descriptor callbacks perform their own I2C transfers before modifying the final buffer. Unit mistakes between Hz and kHz entries can produce wrong divisors. I2C gate close behavior is inconsistent: attach closes the gate after probe, but tuning/init paths only open it.

## Test/Build Signals
Build is gated by `CONFIG_DVB_PLL`; `EXPORT_SYMBOL_GPL(dvb_pll_attach)` and `module_i2c_driver(dvb_pll_driver)` are the compile/link signals. Runtime smoke tests should attach each descriptor family, verify init/sleep availability matches descriptor data, tune representative band edges, and confirm I2C transfers plus cached frequency/bandwidth.
