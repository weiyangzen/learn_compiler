# Research: sources/linux/drivers/net/ethernet/freescale/fec_ptp.c

## Purpose

`fec_ptp.c` provides IEEE 1588/PTP hardware clock support for FEC/ENET variants with enhanced buffer descriptors. It manages the hardware cycle counter, Linux `timecounter`/`cyclecounter` conversion, PHC registration, time/frequency adjustment, hardware timestamp configuration, PPS and periodic output generation, PPS interrupts, and save/restore across MAC resets.

## Important APIs/data structures

- Hardware register macros define 1588 timer control, increment/correction, timestamp, timer global status, timer compare/status channels, and mode bits.
- `fec_ptp_read()` is the `cyclecounter` read callback. It triggers hardware capture, applies a quirk delay for `FEC_QUIRK_BUG_CAPTURE`, and reads `FEC_ATIME`.
- `fec_ptp_start_cyclecounter()` initializes hardware increment, period, timer enable, `cyclecounter`, and `timecounter`.
- PTP clock ops in `fep->ptp_caps` include `fec_ptp_adjfine`, `fec_ptp_adjtime`, `fec_ptp_gettime`, `fec_ptp_settime`, and `fec_ptp_enable`.
- `fec_ptp_set()`/`fec_ptp_get()` implement netdev hardware timestamp configuration state for Tx and Rx.
- PPS/PEROUT state uses `pps_channel`, `reload_period`, `pps_enable`, `next_counter`, `perout_enable`, `perout_timer`, and `perout_stime` in `struct fec_enet_private`.
- `fec_ptp_save_state()` and `fec_ptp_restore_state()` preserve PHC time and correction registers across MAC reset.

## Control flow

- Initialization: `fec_ptp_init()` configures PTP capability metadata, reads optional `fsl,pps-channel`, computes cycle speed/increment, initializes the timer, workqueue, high-resolution timer, optional PPS IRQ, registers the PHC, and starts periodic timekeeping.
- Counter maintenance: `fec_time_keep()` reads the timecounter once per second while the PTP clock is on to avoid 31-bit/32-bit hardware counter overrun.
- Time operations: `gettime` and `settime` verify the PTP clock is enabled under `ptp_clk_mutex`; timecounter updates are protected by `tmreg_lock`.
- Frequency adjustment: `fec_ptp_adjfine()` translates scaled ppm to correction increment/period fields and writes `FEC_ATIME_INC`/`FEC_ATIME_CORR`.
- PPS/PEROUT: `fec_ptp_enable()` dispatches PPS requests to `fec_ptp_enable_pps()` and PEROUT requests to direct compare programming or an hrtimer when the start time is too far beyond the 31-bit compare range. `fec_pps_interrupt()` reloads compare values and emits `PTP_CLOCK_PPS` events when PPS is active.
- Timestamp configuration: `fec_ptp_set()` updates Tx/Rx enable flags that the main driver later checks in enhanced descriptor Tx/Rx paths.
- Stop: `fec_ptp_stop()` disables PPS if active, cancels delayed/perout timers, and unregisters the PHC.

## Dependencies

- Includes Linux PTP clock, timecounter/cyclecounter users through `fec.h`, network device, platform, clock, interrupt, OF, and workqueue facilities.
- Depends on `struct fec_enet_private` from `fec.h`, the main driver's clock enable state, and enhanced descriptor availability.
- Depends on main-driver Tx/Rx paths to consume `hwts_tx_en`, `hwts_rx_en`, and descriptor timestamps.

## Integration points

- Called by `fec_probe()` when enhanced descriptors and a PTP clock are available.
- Called by `fec_restart()`/`fec_stop()` to start the cyclecounter and save/restore state around MAC reset.
- Hardware timestamp netdev operations in `fec_main.c` delegate to `fec_ptp_set()` and `fec_ptp_get()`.
- Tx completion and Rx SKB construction in `fec_main.c` convert descriptor timestamps through `fec_enet_hwtstamp()`, which uses the timecounter initialized here.
- Optional PPS IRQ is requested by name `"pps"` or by the IRQ index passed from the main probe path.

## Risks

- The hardware counter is limited to 31 bits in this configuration, so missed `fec_time_keep()` execution can cause timecounter ambiguity.
- PPS and PEROUT are mutually exclusive in this implementation; enabling one while the other runs returns busy.
- PEROUT start time must be sufficiently in the future; too-close requests are rejected because software may miss compare programming.
- PTP operations must coordinate `ptp_clk_mutex` and `tmreg_lock`; register access while the PTP clock is off returns errors or risks invalid hardware access.
- Save/restore estimates elapsed PHC time using system time across reset; large suspend/resume or clock discontinuities can affect restored PHC continuity.

## Test/build signals

- Probe/runtime signal: PHC registration succeeds and the main driver logs the PHC device when available.
- `ethtool -T` should advertise hardware Tx/Rx timestamping and a PHC index when enhanced descriptors are active.
- `phc2sys`/`testptp` style operations should exercise gettime/settime/adjfine/adjtime/PPS/PEROUT.
- Reset/link-change testing should verify timestamp continuity through `fec_ptp_save_state()` and `fec_ptp_restore_state()`.
- PPS testing should verify the PPS IRQ fires and `ptp_clock_event()` reports events without compare reload stalls.
