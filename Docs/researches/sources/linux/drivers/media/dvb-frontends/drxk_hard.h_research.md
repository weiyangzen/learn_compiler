# Research: sources/linux/drivers/media/dvb-frontends/drxk_hard.h

## Purpose

`drxk_hard.h` is the private state and constant header for the DRX-K DVB-C/DVB-T demodulator driver. It gathers driver version constants, hardware timing constants, mode and state enums, AGC/pre-SAW configuration structures, frontend quality thresholds, MPEG transport settings, firmware bookkeeping, GPIO fields, and the central `struct drxk_state` used by `drxk_hard.c`.

## Important APIs and Data Structures

- Version and hardware constants include `DRXK_VERSION_MAJOR`, `DRXK_VERSION_MINOR`, `DRXK_VERSION_PATCH`, HI I2C timing values, retry limits, JTAG IDs, bit-rate ceilings, and power-down aliases.
- `enum operation_mode` identifies the active demod pipeline: none, QAM Annex A/B/C, or DVB-T.
- `enum drx_power_mode` defines the generic and DRX-K-specific power states consumed by `ctrl_power_mode()` in the implementation.
- `enum agc_ctrl_mode`, `struct s_cfg_agc`, and `struct s_cfg_pre_saw` describe RF/IF AGC loop mode, output limits, speed, top/cutoff current, and pre-SAW sensing.
- DVB-T and QAM enums include constellation, interleave, FFT mode, MPEG stream width, QAM lock range, spin revision, and DVB-T SQI speed.
- `struct drxk_ofdm_sc_cmd_t` models OFDM secondary-controller command parameters, though the implementation mostly passes those parameters directly.
- `struct drxk_state` is the dominant data structure. It embeds `struct dvb_frontend`, cached `dtv_frontend_properties`, device and I2C pointers, demod address, mutex, transfer chunk buffer, hardware capability booleans, host-interface timing, current driver and operation state, AGC configurations, MPEG output flags, DVB-C/DVB-T bitrate and symbol settings, GPIO/antenna settings, firmware pointers, and QAM parameter-count cache.
- Lock-state constants `NEVER_LOCK`, `NOT_LOCKED`, `DEMOD_LOCK`, `FEC_LOCK`, and `MPEG_LOCK` normalize mode-specific lock reports.

## Control Flow

This header does not execute control flow directly. It shapes the control flow in `drxk_hard.c` by defining the state machine values used during attach, initialization, mode switching, tuning, lock polling, and sleep. `m_drxk_state` gates whether callbacks return `-EAGAIN`, `-ENODEV`, or proceed. `m_operation_mode` decides whether calls dispatch to DVB-T or QAM helper paths. Power-mode constants decide which SIO clock domain is disabled during power transitions.

Default AGC and MPEG fields are populated by `init_state()` and later consumed by standard setup, channel setup, strength estimation, and transport stream pin configuration. Firmware fields are filled by the attach path and released by the frontend release callback.

## Dependencies

- Includes `drxk_map.h`, making all register address and bit macros available to the implementation that includes this header.
- Relies on Linux/DVB types visible to the including translation unit: `struct dvb_frontend`, `struct dtv_frontend_properties`, `struct device`, `struct i2c_adapter`, `struct mutex`, `struct completion`, `struct firmware`, and integer aliases.
- It is private to the DRX-K hard driver body; the public board-facing attach config is declared in a separate header outside this work item.

## Integration Points

- `struct drxk_state.frontend` is what `drxk_attach()` returns to the DVB subsystem.
- `struct drxk_state.props` mirrors DVB property cache values used while programming hardware.
- Capability booleans such as `m_has_dvbt` and `m_has_dvbc` determine the dynamic `.delsys` entries exposed to DVB core.
- Configurable fields near the end of `struct drxk_state` mirror board configuration supplied to attach: UIO mask, MERR behavior, single-master I2C mode, I2C bridge disabling, antenna GPIO polarity, firmware name, and QAM SCU parameter count.
- Lock-state constants bridge hardware-specific lock registers to DVB frontend status flags.

## Risks

- `struct drxk_state` mixes persistent hardware capabilities, current runtime state, board configuration, firmware state, and statistics cache. Incorrect initialization order can leave callbacks seeing partially configured fields.
- Many fields are typed as small integers or booleans that directly control register writes. Invalid board-provided values can translate into invalid pad strength, GPIO, clock, or bridge behavior unless masked by the implementation.
- The header has no include guard in the shown source. It is still usable because it is included once by `drxk_hard.c`, but broader reuse would be fragile.
- Comments in `init_state()` indicate some defaults are likely board-specific but are stored in this state object as fixed driver defaults.

## Test and Build Signals

- Compile-time signals include successful inclusion from `drxk_hard.c` and resolution of all types and register macros.
- Runtime validation comes from state transitions: uninitialized to stopped after `init_drxk()`, stopped to DTV started after tuning, and stopped/powered-down/no-device on sleep or failures.
- Tests should exercise both capability combinations: DVB-C capable chips populate Annex A/C delivery systems, DVB-T capable chips populate SYS_DVBT, and unsupported chips fail during capability detection.
- ABI-sensitive checks should ensure `struct drxk_state` remains private and no external file depends on its layout.
