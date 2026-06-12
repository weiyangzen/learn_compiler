# Research: sources/linux/drivers/media/usb/dvb-usb/dtt200u-fe.c

## Purpose
This file implements a custom DVB-T frontend for WideView/Yakumo/Hama/Typhoon/Yuan DTT200U-style USB receivers whose demodulator control is exposed through device-specific USB commands rather than a standard separate demod driver.

## Important APIs/Data Structures
- `struct dtt200u_fe_state` stores the parent `struct dvb_usb_device`, cached status, frontend properties, embedded `struct dvb_frontend`, an 80-byte command buffer, and a mutex.
- `dtt200u_fe_attach` allocates state, initializes the mutex, copies `dtt200u_fe_ops`, and returns the embedded frontend.
- Frontend ops implement `init`, `sleep`, `set_frontend`, `get_frontend`, `get_tune_settings`, `read_status`, `read_ber`, `read_signal_strength`, `read_snr`, `read_ucblocks`, and `release`.
- USB command macros come from `dtt200u.h`, such as `GET_TUNE_STATUS`, `SET_BANDWIDTH`, and `SET_RF_FREQ`.

## Control Flow
The parent driver's frontend attach callback calls `dtt200u_fe_attach`. DVB core calls `set_frontend` with cached delivery parameters. This driver validates bandwidth, writes `SET_BANDWIDTH`, converts frequency to units of 250 kHz, and writes `SET_RF_FREQ`. Status and statistics reads serialize on `data_mutex`, send a one-byte command through `dvb_usb_generic_rw`, and translate returned bytes into DVB frontend status or metric values. Release frees the private state.

## Dependencies
The file includes `dtt200u.h` and depends on dvb-usb generic bulk helpers, Linux DVB frontend types, and the command protocol exposed by DTT200U firmware. It is paired with `dtt200u.c`, which supplies the parent USB driver and calls `dtt200u_fe_attach`.

## Integration Points
`dtt200u.c` installs this frontend into `adap->fe_adap[0].fe`. The common dvb-usb frontend wrapper later replaces `.init` and `.sleep` with power-aware wrappers while preserving this file's original callbacks in adapter state.

## Risks
`dtt200u_fe_get_frontend` returns `state->fep`, but `set_frontend` does not visibly update that cache in this file, so reported frontend parameters may be stale. Only 6, 7, and 8 MHz bandwidths are accepted. All operations share an 80-byte buffer; missing mutex coverage would corrupt commands. Firmware status codes are compact and reverse engineered, so unrecognized values are treated as unlock/failure.

## Test/Build Signals
Build should resolve `dtt200u_fe_attach` for `dtt200u.c`. Runtime tests should tune valid 6/7/8 MHz channels, reject invalid bandwidths, verify lock status, BER, SNR, strength, and uncorrected block reads, and confirm frontend release on disconnect.
