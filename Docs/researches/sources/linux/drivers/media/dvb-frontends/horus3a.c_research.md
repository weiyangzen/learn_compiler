# Research: sources/linux/drivers/media/dvb-frontends/horus3a.c

## Purpose
`horus3a.c` implements the Sony HORUS3A DVB-S/S2 satellite tuner. It powers the tuner up/down and computes PLL, gain, and LPF register settings from satellite frequency and symbol rate.

## Important APIs/Data Structures
`struct horus3a_priv` stores tuned frequency, 7-bit I2C address, adapter, power state, and optional parent tuner-selection callback. `enum horus3a_state` tracks unknown/sleep/active. `horus3a_tuner_ops` provides `.init`, `.release`, `.sleep`, `.set_params`, and `.get_frequency`. Public API is `horus3a_attach()`.

## Control Flow
Attach allocates state, shifts the configured I2C address down to 7-bit form, opens the frontend I2C gate, delays after power-on, disables the IQ generator, programs crystal reference registers, configures single-ended IQ output and crystal-dependent register `0x0e`, enters power save, closes the gate, and installs tuner ops. Tuning optionally notifies the parent that this tuner is active, leaves power save, rounds frequency to MHz, selects divider mode, computes a 15-bit PLL value, chooses F/G controls from frequency bands, computes LPF cutoff for DVB-S or DVB-S2 using symbol-rate formulas, writes PLL and control registers, starts calibration, enables IQ generation, waits 60 ms, and caches the actual frequency. Sleep reverses active blocks into power save.

## Dependencies
The driver uses Linux I2C, delay, slab/module APIs, DVB frontend types, and `horus3a.h`.

## Integration Points
It attaches as a tuner to an existing demodulator frontend and relies on optional `fe->ops.i2c_gate_ctrl`. The parent can provide `set_tuner_callback` to switch multi-tuner RF routing.

## Risks
Many register writes in attach, power-save, and tune paths ignore return codes, so I2C failures may still lead to apparent success. Invalid crystal values only warn and continue with `val = 0`. The header comment references `helene_config`, suggesting copied documentation. The driver assumes a 1 MHz reference in PLL math.

## Test/Build Signals
Build is gated by `CONFIG_DVB_HORUS3A`; `horus3a_attach` is exported GPL. Tests should verify address shifting, crystal choices for 16/24/27 MHz, invalid delivery-system rejection, LPF cutoff limits, gate open/close calls, and cached frequency from divider math.
