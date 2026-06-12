# Research: sources/linux/drivers/net/ethernet/amd/xgbe/xgbe-pps.c

## Purpose
This file programs the MAC pulse-per-second/per-output generator used by the PTP clock interface. It configures a target start time, interval, pulse width, and start/stop command for an indexed PPS output.

## Important APIs and Data Structures
- `xgbe_pps_config()` is the only exported function in this file.
- `struct xgbe_pps_config` supplies `start` and `period` timespec fields from the PTP perout request.
- `get_pps_mask()`, `get_pps_cmd()`, and `get_target_mode_sel()` compute bit fields within `MAC_PPSCR` for a given output index.
- Hardware registers include `MAC_PPSx_TTSR`, `MAC_PPSx_TTNSR`, `MAC_PPSx_INTERVAL`, `MAC_PPSx_WIDTH`, and `MAC_PPSCR`.

## Control Flow
`xgbe_pps_config()` first checks the target-time busy bit for the selected output. For disable requests, it clears the indexed PPS control bits, writes a STOP command, enables the PPS control latch, and returns. For enable requests, it writes the target start seconds/nanoseconds, converts the requested period to hardware ticks using `XGBE_V2_TSTAMP_SSINC`, rejects periods shorter than four ticks, programs interval and 50 percent pulse width, then writes START plus pulse-target mode into `MAC_PPSCR`.

## Dependencies
The implementation depends on XGMAC register macros, PPS bitfield macros, `NSEC_PER_SEC`, and timestamp subsecond increment constants. It assumes the caller serializes access to timestamp/PPS registers.

## Integration Points
- Called by `xgbe_enable()` in `xgbe-ptp.c` for `PTP_CLK_REQ_PEROUT` requests.
- Protected by `pdata->tstamp_lock` in the PTP enable path.
- The number of exposed outputs is reported in `xgbe_ptp_register()` using `pdata->hw_feat.pps_out_num`.

## Risks
The code uses the v2 timestamp subsecond increment constant when converting periods; hardware variants with different timestamp increments must remain compatible with that assumption. It does not locally validate index bounds, so correctness depends on PTP core and `n_per_out`. Very short periods fail with `-EINVAL`, and a busy target register fails with `-EBUSY`.

## Test and Build Signals
Build signals include PPS register macro availability. Runtime validation should use `testptp` or equivalent perout requests to start/stop each advertised output, verify period and duty cycle on hardware, test busy-target behavior, and confirm invalid very short periods are rejected.
