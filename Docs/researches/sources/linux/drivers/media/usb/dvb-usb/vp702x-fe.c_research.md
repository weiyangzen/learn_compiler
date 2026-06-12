# Research: sources/linux/drivers/media/usb/dvb-usb/vp702x-fe.c

## Purpose
`vp702x-fe.c` implements a firmware-driven DVB-S frontend for Twinhan StarBox VP702x devices. It exposes DVB frontend operations while delegating tuning, status, DiSEqC, tone, and voltage commands to USB helpers in `vp702x.c`.

## Important APIs/Data Structures
`struct vp702x_fe_state` embeds `struct dvb_frontend`, stores device pointer, cached voltage/tone, LNB command buffer, lock/signal/SNR values, and status polling intervals. Public entry is `vp702x_fe_attach()`. Frontend ops include `read_status`, `set_frontend`, `diseqc_send_master_cmd`, `set_tone`, and `set_voltage`.

## Control Flow
Status reads are rate-limited by `vp702x_fe_refresh_state()`, which reads firmware status and tuner registers through `vp702x_usb_in_op()`. `set_frontend()` builds an 8-byte tuning command from frequency and symbol rate, computes a checksum, sends it with `vp702x_usb_inout_op()`, and updates polling cadence. LNB and DiSEqC commands reuse the shared device buffer under `buf_mutex`.

## Dependencies
It depends on `vp702x.h`, DVB frontend APIs, jiffies timing, `do_div()`, and USB control helpers provided by `vp702x.c`.

## Integration Points
`vp702x_frontend_attach()` in `vp702x.c` installs this frontend into `adap->fe_adap[0].fe`. The frontend private state talks through `struct vp702x_device_state` allocated by the main driver.

## Risks
Many frontend operations depend on undocumented firmware reply semantics. BER and uncorrected block reads return zero because unsupported. DiSEqC messages longer than four bytes are rejected. Shared buffer locking is critical to avoid command corruption.

## Test/Build Signals
Build requires the `vp702x_usb_inout_op()` and `vp702x_usb_in_op()` symbols. Runtime signals include successful tuning replies, lock status changes, signal/SNR reads, voltage/tone commands, and frontend registration as `Twinhan DST-like frontend`.
