# Research: sources/linux/drivers/media/dvb-frontends/drxd.h

## Purpose
Public board-facing interface for the Micronas DRXD DVB-T demodulator driver. It lets bridge/card drivers describe a DRXD instance and call `drxd_attach()` to obtain a `struct dvb_frontend`.

## Important APIs/Data Structures
- `struct drxd_config` carries the hardware integration contract: demodulator I2C addresses/revision, PLL address/type, oscillator clock, intermediate frequency, MPEG RS byte insertion, and whether the demodulator should control the tuner I2C gate.
- `DRXD_PLL_NONE`, `DRXD_PLL_DTT7520X`, and `DRXD_PLL_MT3X0823` identify supported PLL wiring choices, though the implementation file mainly relies on the other fields.
- `osc_deviation(void *priv, s16 dev, int flag)` is an optional board callback used by the hard driver to retrieve or publish oscillator deviation compensation.
- `drxd_attach()` is exported when `CONFIG_DVB_DRXD` is reachable and otherwise replaced with a logging inline stub returning `NULL`.

## Control Flow
This header has no runtime flow by itself. At compile time, the `IS_REACHABLE(CONFIG_DVB_DRXD)` branch decides whether callers link to the real driver attach symbol or get the disabled-driver stub. At runtime, callers populate `struct drxd_config`, pass private board data and an `i2c_adapter` to `drxd_attach()`, and then interact with the returned DVB frontend through standard DVB core callbacks.

## Dependencies
- Includes `<linux/types.h>` for fixed-width types and `<linux/i2c.h>` for `struct i2c_adapter`.
- Refers to `struct device` and `struct dvb_frontend` without defining them locally; consumers include the relevant Linux device/media headers through their normal driver context.
- Depends on Kconfig symbol `CONFIG_DVB_DRXD` for real-vs-stub attach behavior.

## Integration Points
- Implemented by `drxd_hard.c`, which copies `struct drxd_config` into `struct drxd_state` during `drxd_attach()`.
- `demod_address`, `clock`, `IF`, `insert_rs_byte`, `disable_i2c_gate_ctrl`, and `osc_deviation` directly influence initialization, I2C addressing, MPEG output configuration, and clock correction in `drxd_hard.c`.
- Board drivers use this header as the only supported attachment boundary; firmware tables and register maps remain internal to the DRXD implementation.

## Risks
- Incorrect `demod_address` or gate-control configuration can make the driver fail probing or wedge a shared tuner I2C bus, as the file comment warns.
- `clock` must match the hardware oscillator constraints enforced in `InitCC()`; invalid values cause initialization failure.
- `osc_deviation` is an unconstrained callback pointer from board code, so mismatched units or return semantics can destabilize frequency correction.
- Some configuration fields, such as PLL type/revision, are part of the ABI even if this subset of implementation code does not use them heavily.

## Test/Build Signals
- Build signal: callers compile only if `struct drxd_config` and `drxd_attach()` declarations match the implementation and board usage.
- Runtime probe signal: `drxd_attach()` returns `NULL` and logs either the disabled-driver message from the stub or `drxd: not found` from the implementation on I2C probe failure.
- Functional signal: successful attach yields a DVB-T frontend whose later `.init`, `.set_frontend`, `.read_status`, and `.i2c_gate_ctrl` paths exercise these configuration fields.
