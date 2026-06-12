# Research: sources/linux/drivers/media/usb/dvb-usb/dtt200u.c

## Purpose
This file implements the dvb-usb driver for WideView/Yakumo/Hama/Typhoon/Yuan/Miglia DTT200U and WT220U USB2.0 DVB-T receivers. It defines device state, power/stream/PID/remote callbacks, several firmware/property variants, USB IDs, and module registration.

## Important APIs/Data Structures
- `struct dtt200u_state` stores an 80-byte shared command buffer.
- `dtt200u_power_ctrl` sends `SET_INIT` on power-up.
- `dtt200u_streaming_ctrl` writes `SET_STREAMING` and resets the PID table when stopping.
- `dtt200u_pid_filter` writes PID entries with `SET_PID_FILTER`.
- `dtt200u_rc_query` decodes NEC/NECX remote packets and reports them through rc-core.
- `dtt200u_frontend_attach` uses the custom `dtt200u_fe_attach`.
- Property blocks cover DTT200U, WT220U, Freecom, ZL0353, and Miglia variants.

## Control Flow
`dtt200u_usb_probe` tries multiple property blocks until `dvb_usb_device_init` succeeds. The common framework handles firmware loading, state allocation, stream setup, frontend attach, and rc-core remote setup. Runtime feed control calls `dtt200u_streaming_ctrl` and `dtt200u_pid_filter`. Remote polling reads five bytes with `GET_RC_CODE`, validates NEC command checksum, then emits keydown, repeat, or keyup events.

## Dependencies
The file includes `dtt200u.h`, depends on `dtt200u-fe.c` for frontend attach, and uses common dvb-usb bulk control helpers. It depends on Cypress FX2 firmware loading, rc-core protocol constants, and USB ID macros.

## Integration Points
The property blocks integrate with the common dvb-usb lifecycle. Device variants differ by firmware file, endpoint, and whether they expose a complete adapter/frontend configuration. The Miglia property is used only as a cold firmware-loader that later re-enumerates as another warm ID.

## Risks
Several property blocks duplicate configuration with small endpoint/firmware differences; accidental drift can break a variant. The PID filter is mandatory (`DVB_USB_ADAP_NEED_PID_FILTERING`), so feeds depend on correct PID table programming. The shared command buffer is protected by `d->data_mutex`; future command paths must keep that locking. RC decoding assumes NEC byte layout and checksum behavior.

## Test/Build Signals
Build should link with `dtt200u_fe_attach`. Runtime signals include successful firmware upload for each firmware name, warm re-enumeration, frontend creation, stream data on endpoint `0x02` or `0x06`, PID-filtered tuning, stop-time PID reset, and rc-core NEC keydown/repeat/keyup events.
