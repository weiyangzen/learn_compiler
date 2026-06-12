# Research: sources/linux/drivers/media/dvb-frontends/dib3000mc.c

## Purpose
This file implements the DiBcom 3000MC/P COFDM DVB-T demodulator driver. It provides I2C register access, chip identification, demod initialization, bandwidth/timing setup, output-mode control, autosearch, tuning, status and metric reads, PID filtering, I2C enumeration for multiple demods, tuner I2C-master access, config updates, and the exported frontend attach function.

## Important APIs/data structures
- `struct dib3000mc_state` owns the embedded frontend, current config pointer, I2C address/adapter, `dibx000_i2c_master`, timing frequency state, current bandwidth, device id, and SFN workaround flag.
- `dib3000mc_read_word()` and `dib3000mc_write_word()` perform 16-bit register access over I2C using the demod address shifted to 7-bit form.
- `dib3000mc_identify()` validates DiBcom vendor id `0x01b3` and device ids `0x3001` or `0x3002`.
- `dib3000mc_set_output_mode()` maps output modes such as high-Z, MPEG2 parallel/serial/FIFO, and diversity to SMO/output registers while preserving PID-parse state.
- `dib3000mc_set_bandwidth()`, `dib3000mc_set_timing()`, `dib3000mc_set_channel_cfg()`, and `dib3000mc_tune()` program bandwidth, timing, FFT/guard/modulation/FEC, impulse noise, adaptation, diversity delay, and demod restart behavior.
- Exported helpers include `dib3000mc_get_tuner_i2c_master()`, `dib3000mc_pid_control()`, `dib3000mc_pid_parse()`, `dib3000mc_set_config()`, `dib3000mc_i2c_enumeration()`, and `dib3000mc_attach()`.

## Control flow
Attach allocates state, stores config/I2C/address, initializes the embedded frontend ops, identifies the chip, initializes the shared DiBcom I2C master, writes a startup register, and returns the frontend. Release exits the I2C master and frees state.

Initialization writes demod defaults: output high-Z, AGC, phase/impulse noise, PWM, bandwidth, mobile mode, MPEG/FIFO output options, and other demod control registers. Sleep writes the power control register.

`dib3000mc_set_frontend()` temporarily disables output, stores bandwidth, configures bandwidth, copies the module-parameter SFN workaround flag, invokes the attached tuner if present, and if key parameters are AUTO, starts autosearch and polls IRQ status up to about one second. On successful autosearch it reads TPS through `get_frontend()`, then calls `dib3000mc_tune()` and re-enables MPEG2 FIFO output.

`dib3000mc_tune()` programs the channel config, applies the optional SFN workaround, adjusts adaptation and FFT-dependent registers, and may update timing if the demod indicates timing correction is needed. Status maps bits from register 509 to `FE_HAS_*`; BER, uncorrected blocks, and signal strength read counters/registers directly, while SNR currently returns zero.

I2C enumeration walks demods from the end of the chain, tries assigned and default addresses, sets each new address, then disables output for all enumerated demods.

## Dependencies
- Linux I2C, allocation, module parameter, and DVB frontend APIs.
- `dib3000mc.h` for public config and declarations.
- `dibx000_common.h` for AGC config, I2C master helpers, output-mode constants, bandwidth conversion, and DiBcom common types.
- Optional external tuner ops installed in `fe->ops.tuner_ops`.

## Integration points
- Exported attach and enumeration functions are used by board/bridge drivers for single or multi-demod designs.
- `dib3000mc_get_tuner_i2c_master()` exposes the demod-controlled tuner I2C bus with optional gating.
- PID control and parse helpers allow bridge code to use demod-side PID filtering.
- Config can be replaced after attach through `dib3000mc_set_config()`, affecting future init/tune/output behavior.

## Risks
- I2C read/write allocate small buffers on every transaction; allocation failure on reads returns zero, which can look like valid unlocked state.
- Autosearch returns zero for no channel found rather than a hard error, so callers must inspect lock status after tuning.
- `dib3000mc_read_snr()` is a placeholder returning zero, so consumers should not treat it as real RF quality.
- Multiple magic register writes and TODO comments indicate hardware-specific behavior that should be changed only with device validation.
- I2C address handling uses shifted values (`i2c_addr >> 1`) in transfers; board-provided addresses must match this convention.

## Test/build signals
- Build requires `CONFIG_DVB_DIB3000MC`, `dibx000_common.h`, and DVB frontend APIs.
- Attach success requires vendor id `0x01b3` and device id `0x3001` or `0x3002`.
- Runtime health is visible through successful init, tuner invocation, `read_status()` lock bits, valid TPS fields from `get_frontend()`, and BER/UNC/strength counters.
- Regression coverage should include attach failure, multi-demod enumeration, 5/6/7/8 MHz bandwidths, fixed and AUTO tune parameters, SFN workaround toggling, PID parse/control, tuner I2C master gating, output modes, and sleep/release behavior.
