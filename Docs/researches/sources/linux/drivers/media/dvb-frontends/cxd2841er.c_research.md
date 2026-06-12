# Research: sources/linux/drivers/media/dvb-frontends/cxd2841er.c

## Purpose

`cxd2841er.c` implements the Sony CXD2837/2838/2841/2843/2854ER demodulator family. It supports satellite DVB-S/S2 and terrestrial/cable DVB-T/T2/C plus selected ISDB-T variants through two attach entry points, a private demodulator state machine, direct I2C register access, tuner callbacks, DiSEqC/tone control for satellite mode, and DVBv5 statistics.

## Important APIs/data structures

- `struct cxd2841er_priv` stores the frontend, I2C adapter, SLVX/SLVT addresses, config, state, active delivery system, xtal, caps, flags, and stat throttle time.
- `enum cxd2841er_state` tracks `STATE_SHUTDOWN`, `STATE_SLEEP_S`, `STATE_ACTIVE_S`, `STATE_SLEEP_TC`, and `STATE_ACTIVE_TC`.
- `cxd2841er_attach_s()` and `cxd2841er_attach_t_c()` call the shared attach routine and export satellite or terrestrial/cable ops.
- `cxd2841er_dvbs_s2_ops` and `cxd2841er_t_c_ops` expose separate DVB frontend operation tables.
- Low-level helpers `cxd2841er_write_regs`, `read_regs`, and `set_reg_bits` implement banked I2C access to SLVX/SLVT.
- Monitor helpers read carrier offset, BER, packet errors, CNR/SNR, and AGC strength per delivery system.

## Control flow

Attach allocates private state, derives SLVX and SLVT I2C addresses from config, probes chip ID, customizes the frontend name/delivery systems for the detected chip, then copies either satellite or terrestrial/cable ops. Init moves the demodulator from shutdown into the appropriate sleep state and applies global IF AGC, TS, and stats initialization.

Satellite tuning (`cxd2841er_set_frontend_s`) optionally tunes the tuner early, transitions from sleep or retunes active S/S2, programs symbol rate, tunes the external tuner when needed, performs `tune_done`, waits for lock based on symbol rate, reads carrier offset, and resets stat state. `cxd2841er_tune_s` can apply carrier-offset correction by adjusting cached frequency and retuning.

Terrestrial/cable tuning (`cxd2841er_set_frontend_tc`) optionally sleeps when changing systems, dispatches to DVB-T, DVB-T2, ISDB-T, or DVB-C activation paths, sets PLP/profile for T2, normalizes unsupported DVB-C bandwidth to 8 MHz, runs tuner setup, starts acquisition, and optionally waits up to 2.5 seconds for lock. `cxd2841er_tune_tc` similarly applies carrier-offset correction after lock.

Stats flow is centralized in `cxd2841er_get_frontend()`: it reads status, always updates strength while active, throttles heavier stats to once per second, and reads SNR/CNR, packet errors, and BER only after lock. State transitions explicitly disable TS output, ADC clocks, demod clocks, Hi-Z settings, and mode-specific settings when sleeping or shutting down.

## Dependencies

The file depends on Linux DVB frontend APIs, direct I2C transfers, delay/jiffies helpers, integer log/math helpers, `cxd2841er.h`, and `cxd2841er_priv.h`. It relies on tuner ops for `set_params` and optionally `get_if_frequency` when `CXD2841ER_AUTO_IFHZ` is set. No regmap is used.

## Integration points

Board drivers provide `struct cxd2841er_config` with I2C address, xtal, and flags. `CXD2841ER_USE_GATECTRL`, `AUTO_IFHZ`, `TS_SERIAL`, `ASCOT`, `EARLY_TUNE`, `NO_WAIT_LOCK`, `NO_AGCNEG`, and `TSBITS` alter hardware integration behavior. DVB core uses the selected ops table for init, tune, read status, get frontend, I2C gate, and satellite controls.

## Risks

- The driver is a large register-programming state machine; wrong state transitions return `-EINVAL` and can leave the demodulator asleep or active with TS disabled.
- Some attach-time ops data (`cxd2841er_t_c_ops`) is static and mutated for detected chips, so concurrent heterogeneous devices require care.
- Bandwidth and xtal combinations are restricted, especially ISDB-T 7/8 MHz support requiring 24 MHz xtal.
- Several stat formulas are empirical or scaled to preserve BER ratios rather than expose raw hardware counters.
- Carrier-offset correction mutates cached frequency and retunes, which can surprise callers and increases tune time.
- DiSEqC operations only allow S/S2 sleep or active states and have a fixed polling timeout.

## Test/build signals

Build with `CONFIG_DVB_CXD2841ER` and board users for both attach entry points. Runtime signals include chip ID recognition for each supported family member, init to correct sleep state, successful locks across S/S2/T/T2/C/ISDB-T as applicable, correct TS mode for serial/parallel flags, optional I2C gate behavior, DiSEqC transmit completion, carrier-offset retune behavior, and DVBv5 stat updates no more often than once per second.
