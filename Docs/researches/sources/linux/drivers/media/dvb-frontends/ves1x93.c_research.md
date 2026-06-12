# Research: sources/linux/drivers/media/dvb-frontends/ves1x93.c

## Purpose
Implements the VLSI VES1893/VES1993 DVB-S QPSK demodulator driver. It identifies the chip revision, selects the matching initialization table, programs inversion, FEC, symbol rate, LNB voltage, and reports frontend status and statistics.

## Important APIs/Data Structures
- `struct ves1x93_state` stores I2C/config pointers, embedded frontend, inversion, initialization tables, demod type, and current frequency.
- `init_1893_tab`, `init_1993_tab`, and matching write masks drive table-based initialization.
- `ves1x93_attach()` probes register `0x1e`, selects VES1893 or VES1993 behavior, and returns the frontend.
- `ves1x93_ops` advertises SYS_DVBS capabilities and frontend callbacks including `.i2c_gate_ctrl` and `.set_voltage`.

## Control Flow
Attach allocates state and reads identity. Init iterates the selected table and writes only entries enabled by the write mask, applying PWM inversion when configured. Tuning calls the tuner, closes the I2C gate, writes inversion and FEC, computes symbol-rate timing/filter registers, then caches inversion and frequency. Status polling retries odd VES1893 sync combinations before translating bits to DVB status flags.

## Dependencies
Uses `media/dvb_frontend.h`, I2C transfer APIs, delays, allocation helpers, module parameters, and `ves1x93.h` for config. It assumes tuner callbacks may be chained through `fe->ops.tuner_ops`.

## Integration Points
Board drivers attach through `ves1x93_attach()`. Satellite control integrates through `set_voltage()` and DiSEqC-related frontend callers can use the demod's I2C gate. Tuner drivers are invoked before demod symbol-rate setup.

## Risks
Many register writes ignore return values, so partial I2C failures can masquerade as successful tuning. VES1993 has a special path avoiding `ves1x93_clr_bit()` because it may lose lock. `get_frontend()` derives AFC using symbol rate and cached frequency, so stale property-cache values can affect reporting.

## Test/Build Signals
Build with `CONFIG_DVB_VES1X93`. Runtime checks should cover identity values `0xdc`, `0xdd`, and `0xde`, table initialization, tuner callback sequencing, supported FEC/inversion modes, lock reporting from register `0x0e`, and LNB voltage writes to register `0x1f`.
