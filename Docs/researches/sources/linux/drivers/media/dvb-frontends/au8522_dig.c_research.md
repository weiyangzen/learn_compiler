# Research: sources/linux/drivers/media/dvb-frontends/au8522_dig.c

## Purpose
`au8522_dig.c` implements the digital DVB frontend half of the Auvitek AU8522 hybrid chip, exposing ATSC 8VSB and J.83 Annex B QAM64/QAM256 demodulation through `struct dvb_frontend_ops`. It programs modulation-specific register tables, coordinates the external tuner through DVB tuner ops, reports lock/statistics, and shares common state and helper routines with the AU8522 analog decoder through `au8522_priv.h`.

## Important APIs/Data Structures
- `struct mse2snr_tab` plus `vsb_mse2snr_tab`, `qam64_mse2snr_tab`, and `qam256_mse2snr_tab` convert demodulator MSE register values into SNR in dB times ten.
- `VSB_mod_tab`, `QAM64_mod_tab`, `QAM256_mod_tab`, and `QAM256_mod_tab_zv_mode` are register/data scripts used by `au8522_enable_modulation()`.
- `au8522_attach()` is the exported attach entry point; it obtains or reuses shared AU8522 state, installs `au8522_ops`, initializes the chip, and leaves the I2C gate open.
- `au8522_ops` advertises `{ SYS_ATSC, SYS_DVBC_ANNEX_B }`, 54-858 MHz tuning, 62.5 kHz step size, QAM64/QAM256/8VSB caps, and callbacks for init, sleep, I2C gate, tune, status, SNR, BER, strength, uncorrected blocks, and release.
- Module parameters are `debug` and `zv_mode`; `zv_mode` changes the QAM256 initialization sequence for ZeeVee modulator compatibility.

## Control Flow
Attach calls `au8522_get_state()`, copies `struct au8522_config`, marks `AU8522_DIGITAL_MODE`, copies frontend ops, initializes the chip through `au8522_init()`, and opens the demod I2C gate. Tuning enters `au8522_set_frontend()`, short-circuits unchanged frequency/modulation pairs, calls `fe->ops.tuner_ops.set_params()` behind the I2C gate, waits for tuner settling, then calls `au8522_enable_modulation()` to replay the selected modulation table and set IF registers. Status reads inspect demod status registers that differ between VSB and QAM, optionally combine tuner lock as carrier/signal depending on `config.status_mode`, cache `state->fe_status`, and update the LED. SNR reads select the modulation-specific MSE register and lookup table, then optionally adjust LED color based on configured thresholds.

## Dependencies
This file depends on Linux kernel module, delay, and DVB frontend APIs, plus `au8522.h` and `au8522_priv.h`. Most low-level operations are provided elsewhere: `au8522_writereg()`, `au8522_readreg()`, `au8522_init()`, `au8522_sleep()`, shared state allocation/release, I2C gate control, analog I2C gate control, and LED control. It also depends on externally installed tuner ops for actual RF tuning.

## Integration Points
Board drivers call `au8522_attach()` with `struct au8522_config` and an I2C adapter, then attach a tuner through the returned frontend. The driver calls tuner `set_params()` and `get_status()` via DVB ops and uses `i2c_gate_ctrl()` to protect access. It exposes `au8522_attach` with `EXPORT_SYMBOL_GPL`, so integration is static attach rather than device-tree/I2C-driver probing in this file. The shared AU8522 state makes this digital module coordinate with the analog decoder module.

## Risks
Register programming is table-driven and hardware-specific, so small table changes can break lock behavior. `zv_mode` changes QAM256 timing and register writes globally via a module parameter, which can alter normal QAM256 behavior. Status interpretation depends on `status_mode`; boards with mismatched tuner lock behavior can under-report or over-report signal/carrier. BER is implemented as the same value as uncorrected blocks, so consumers expecting true BER precision may be misled. The code assumes shared-state helpers return a usable state after nonzero `instance`; if helper semantics change, attach error handling is fragile.

## Test/Build Signals
Build coverage comes from compiling the DVB frontend module with AU8522 support and ensuring `au8522_attach` resolves with the shared AU8522 core/analog objects. Runtime signals include successful attach/init, tuner `set_params()` succeeding, status progressing to `FE_HAS_LOCK`, SNR lookup returning 0 for all supported modulations, LED changes following lock/SNR thresholds, and no I2C transfer errors during table replay. Exercise both `zv_mode=1` and `zv_mode=0` for QAM256 regressions.
