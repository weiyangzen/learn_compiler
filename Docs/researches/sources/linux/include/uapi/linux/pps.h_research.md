# Research: sources/linux/include/uapi/linux/pps.h

## Purpose
Defines the Pulse-Per-Second userspace ABI for timestamp capture, source capabilities, fetch operations, and kernel-consumer binding.

## Important APIs/Data Structures
Key items are source/capability/mode bit masks, `struct pps_ktime` and compat variant, `struct pps_kinfo`, `struct pps_kparams`, `struct pps_fdata`, `struct pps_bind_args`, and ioctls `PPS_GETPARAMS`, `PPS_SETPARAMS`, `PPS_GETCAP`, `PPS_FETCH`, and `PPS_KC_BIND`.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 5 ioctl-style command encodings. Representative structs: `pps_ktime`, `pps_ktime_compat`, `pps_kinfo`, `pps_kinfo_compat`, `pps_kparams`, `pps_fdata`, `pps_fdata_compat`, `pps_bind_args`. Representative enums: none found in this header. Representative macros: `_PPS_H_`, `PPS_VERSION`, `PPS_MAX_SOURCES`, `PPS_API_VERS_1`, `PPS_API_VERS`, `PPS_MAX_NAME_LEN`, `PPS_TIME_INVALID`, `PPS_CAPTUREASSERT`, `PPS_CAPTURECLEAR`, `PPS_CAPTUREBOTH`, `PPS_OFFSETASSERT`, `PPS_OFFSETCLEAR`, `PPS_CANWAIT`, `PPS_CANPOLL`, `PPS_ECHOASSERT`, `PPS_ECHOCLEAR`.

## Control Flow
Userspace queries capabilities, sets capture/offset parameters, fetches assert/clear timestamps with optional timeout, and may bind a kernel PPS consumer to a source.

## Dependencies
Includes `linux/types.h` and `linux/ioctl.h`; structure packing is explicitly noted for compat layout. Direct includes: `linux/types.h`, `linux/ioctl.h`. Include guard: `_PPS_H_`. Representative ioctl commands: `PPS_GETPARAMS`, `PPS_SETPARAMS`, `PPS_GETCAP`, `PPS_FETCH`, `PPS_KC_BIND`.

## Integration Points
Used by `/dev/pps*`, time synchronization daemons such as chrony/ntpd, GPIO/serial PPS drivers, and kernel PPS consumers.

## Risks
Time structure layout and sequence handling are core ABI. Timeout/fetch behavior must distinguish assert and clear events correctly, and compat struct layout is intentionally constrained.

## Test/Build Signals
Signals include pps-tools compile compatibility, ioctl round trips, timestamp fetch timeout tests, compat layout tests, and driver tests with synthetic PPS sources.
