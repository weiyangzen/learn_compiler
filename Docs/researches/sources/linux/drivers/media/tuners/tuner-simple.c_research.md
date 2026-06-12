# Research: sources/linux/drivers/media/tuners/tuner-simple.c

## Purpose
Implements the generic "simple" four-control-byte tuner driver for many analog, radio, and some digital TV tuner modules listed in `tuner-types.c`.

## Important APIs/Data Structures
`struct tuner_simple_priv` tracks instance number, last PLL divider, I2C properties, shared-instance list node, tuner type, `struct tunertype` pointer, cached frequency/bandwidth, and radio mode. `simple_tuner_ops` provides init, sleep, analog tuning, digital tuning, register calculation, release, frequency/bandwidth/status, and RF strength. Public export is `simple_tuner_attach()`.

## Control Flow
Attach validates the tuner type, optionally probes the I2C address through the frontend gate, obtains shared state with `hybrid_tuner_request_state()`, installs ops, and copies the database name into `tuner_ops.info.name`. Analog tuning enters `simple_set_params()`, branches to radio or TV, picks matching `tuner_params`, selects range config/control bytes, applies standard-specific and RF-input tweaks, writes I2C bytes, and runs post-tune actions. Digital tuning uses the frontend property cache, computes PLL divider from stepsize and IF, optionally gates I2C, and writes four tuner bytes.

## Dependencies
Depends on V4L2 analog parameter and standard masks, DVB frontend property cache, `tuner-i2c.h`, `tuner-simple.h`, and the exported `tuners` database from `tuner-types.c`.

## Integration Points
Tuner core and board drivers call `simple_tuner_attach()`. Digital demods can use `.calc_regs` when they program the tuner through their own I2C path. Optional `fe->ops.analog_ops.standby`, `i2c_gate_ctrl`, and `i2c_clients_command(TUNER_SET_CONFIG)` integrate with demods and TDA9887 IF helpers.

## Risks
Many model-specific branches encode hardware quirks; regressions can affect only one tuner ID. Module parameters `offset`, `atv_input`, and `dtv_input` alter global behavior. `tuner_stereo()` for `TUNER_PHILIPS_FM1216MK5` returns `status | TUNER_STEREO`, making any status nonzero look stereo.

## Test/Build Signals
Build requires `CONFIG_MEDIA_TUNER_SIMPLE` and `tuner-types.c` symbols. Runtime signals include attach logs, I2C transfer warnings, analog PAL/NTSC/SECAM tuning, radio tuning, digital `.set_params` and `.calc_regs`, and shared instance release behavior.
