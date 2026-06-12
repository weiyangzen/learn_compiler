# Research: sources/linux/drivers/media/dvb-frontends/drxk_hard.c

## Purpose

`drxk_hard.c` implements the Linux DVB frontend driver body for DRX-K DVB-C/DVB-T demodulators. It owns device probing, firmware or ROM microcode setup, low-level demodulator register access, power and I2C bridge control, DVB-C Annex A/C and DVB-T tuning, MPEG transport stream output setup, frontend statistics, and the exported `drxk_attach()` entry point.

The file is register-programming heavy. Most behavior is expressed as ordered writes to address macros from `drxk_map.h`, with driver state held in `struct drxk_state` from `drxk_hard.h`.

## Important APIs and Data Structures

- `drxk_attach(const struct drxk_config *config, struct i2c_adapter *i2c)` allocates `struct drxk_state`, copies board configuration fields, initializes defaults, optionally loads firmware, initializes hardware, fills DVB frontend statistics fields, and returns `&state->frontend`.
- `drxk_ops` is the `struct dvb_frontend_ops` implementation. It provides `.release`, `.sleep`, `.i2c_gate_ctrl`, `.set_frontend`, `.get_tune_settings`, `.read_status`, `.read_signal_strength`, `.read_snr`, and `.read_ucblocks`.
- Low-level bus helpers include `drxk_i2c_lock()`, `drxk_i2c_unlock()`, `drxk_i2c_transfer()`, `i2c_read1()`, `i2c_write()`, `i2c_read()`, `read16_flags()`, `read32_flags()`, `write16_flags()`, `write32_flags()`, and `write_block()`.
- Device command helpers include `hi_command()`, `hi_cfg_command()`, `scu_command()`, `dvbt_sc_command()`, `bl_chain_cmd()`, `bl_direct_cmd()`, and `download_microcode()`.
- Mode setup flows are split into DVB-T helpers (`set_dvbt_standard()`, `set_dvbt()`, `dvbt_start()`, `get_dvbt_lock_status()`, `power_down_dvbt()`) and QAM helpers (`set_qam_standard()`, `set_qam()`, `qam_set_symbolrate()`, `qam_demodulator_command()`, `set_qam16()` through `set_qam256()`, `get_qam_lock_status()`, `power_down_qam()`).
- MPEG TS helpers include `mpegts_configure_pins()`, `mpegts_dto_init()`, `mpegts_dto_setup()`, `mpegts_configure_polarity()`, `mpegts_start()`, and `mpegts_stop()`.
- `struct drxk_state` fields used here include frontend/cache state, demod I2C address, bus mutex, capabilities, power state, current operation mode, AGC presets, MPEG output polarity/width/static clock parameters, firmware pointer/name, GPIO antenna switching fields, and cached frontend status.

## Control Flow

Attach starts in `drxk_attach()`: allocate state, copy board configuration, initialize static defaults via `init_state()`, set default GPIO antenna state, install `drxk_ops`, then either request configured microcode and call `load_firmware_cb()` or initialize immediately with `init_drxk()`. `init_drxk()` powers the chip, checks identity and capabilities, configures host interface timing, resets clock domains, initializes bootloader and optional firmware, stamps driver version values, configures MPEG output/GPIO, determines supported delivery systems, and transitions to `DRXK_STOPPED` or `DRXK_POWERED_DOWN`.

Tuning enters through `drxk_set_parameters()`. It rejects missing or failed hardware states, tunes the external tuner through the frontend tuner ops with the I2C gate opened, snapshots DVB properties into `state->props`, switches operation mode when the delivery system changes, asks the tuner for IF frequency, and calls `start()`. `start()` dispatches to `set_qam()` for DVB-C Annex A/C or to `mpegts_stop()`, `set_dvbt()`, and `dvbt_start()` for DVB-T.

Operation mode switching is centralized in `setoperation_mode()`. It disables hardware lock indication, powers down the previous DVB-T or QAM pipeline, sets the new `m_operation_mode`, and calls either `set_dvbt_standard()` or `set_qam_standard()` to configure channel-independent blocks for that standard.

Statistics are read through `drxk_get_stats()`, which calls `get_lock_status()` and maps `MPEG_LOCK`, `FEC_LOCK`, and `DEMOD_LOCK` into DVB frontend status bits. It estimates strength from AGC, reads CNR only after demod lock, and reads pre/post bit and packet counters only after FEC lock. Legacy `.read_status`, `.read_signal_strength`, `.read_snr`, and `.read_ucblocks` wrappers expose those values through older DVB callbacks.

Power management uses `ctrl_power_mode()` and `power_down_device()`. Before deeper power modes it stops MPEG output and active demod blocks, disables the OFDM token ring, writes SIO power mode registers, and may ask the HI command path to sleep.

## Dependencies

- Linux kernel headers: module, firmware, I2C, delay, integer log, DVB frontend, and support macros.
- Local headers: `drxk_hard.h` supplies state, enums, and constants; `drxk_map.h` supplies register addresses and bit masks through that header; `drxk.h` supplies the public attach config, but it is outside this work item's source list.
- External firmware may be loaded through `request_firmware()` when `config->microcode_name` is set. The driver can continue with internal firmware if loading fails.
- External tuner callbacks are required for real tuning, especially `set_params()` and `get_if_frequency()`.

## Integration Points

- The exported symbol `drxk_attach()` is the board-driver integration point. Board code supplies I2C adapter and config fields such as address, single-master mode, microcode name, QAM command parameter count, I2C bridge policy, antenna GPIO, transport stream mode, clocking, and pad strength.
- The DVB core calls `drxk_ops` methods after attach. The driver's supported delivery systems are filled dynamically during hardware capability detection.
- The I2C bridge callback `drxk_gate_ctrl()` exposes tuner-bus access through DRX-K host-interface commands unless `no_i2c_bridge` disables it.
- Tuner integration is bidirectional: the demod opens its gate and calls tuner `set_params()`, then consumes tuner IF frequency to program the frequency shifter.
- GPIO antenna switching is tied to QAM versus DVB-T mode selection through `switch_antenna_to_qam()` and `switch_antenna_to_dvbt()`.

## Risks

- Initialization and tuning rely on long, ordered register-write sequences. Reordering or omitting apparently redundant writes can break hardware bring-up.
- `drxk_set_parameters()` calls `setoperation_mode()` and `start()` without checking every returned status, so some setup failures can be reported later through lock or statistics behavior rather than immediately.
- Firmware compatibility is subtle. `set_qam()` auto-probes two-parameter versus four-parameter QAM SCU commands when `qam_demod_parameter_count` is zero, then caches the selected count.
- Several board-sensitive defaults are hard-coded in `init_state()` and noted as FIXME candidates for config migration.
- I2C access has two modes: regular adapter transfers and locked `__i2c_transfer()` while `drxk_i2c_exclusive_lock` is set. Incorrect lock state can affect shared-bus behavior.
- Hardware timeout loops depend on jiffies and bounded retry constants. Bad firmware or bus failures can leave the state at `DRXK_NO_DEV`.

## Test and Build Signals

- Build coverage should compile this file with `CONFIG_DVB_DRXK` reachable, ensuring all register macros from `drxk_map.h`, state fields from `drxk_hard.h`, and public config declarations from `drxk.h` remain consistent.
- Runtime smoke signals are attach logs: device identity, detected DRX-39xxK spin and crystal, driver version, and `frontend initialized`.
- Functional tests need hardware or emulation: attach/probe, optional firmware load, tuner gate open/close, DVB-C Annex A/C tune, DVB-T tune, lock-status progression, statistics counters, MPEG TS output, sleep/restart, and antenna GPIO switching.
- Error-path tests should cover missing firmware, missing tuner `get_if_frequency`, unsupported delivery systems, unsupported capabilities, I2C failures, and QAM parameter-count mismatch.
