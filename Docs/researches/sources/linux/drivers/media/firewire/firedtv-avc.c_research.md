# Research: sources/linux/drivers/media/firewire/firedtv-avc.c

## Purpose
Implements the FireDTV AV/C command protocol, vendor-specific tuning and CI commands, remote-control notifications, PID filter commands, tuner-status parsing, and CMP point-to-point connection management.

## Important APIs/Data Structures
- `struct avc_command_frame` and `struct avc_response_frame` overlay `fdtv->avc_data`.
- Public helpers include `avc_recv()`, `avc_tuner_status()`, `avc_tuner_dsd()`, `avc_tuner_set_pids()`, `avc_tuner_get_ts()`, `avc_identify_subunit()`, `avc_lnb_control()`, remote-control registration, CA helpers, and CMP connection helpers.
- Module parameters `debug` and `fake_ca_system_ids` affect logging and reported CA system IDs.

## Control Flow
Callers build commands while holding `avc_mutex`, set `avc_data_length`, and call `avc_write()`, which writes to the FireWire FCP command register and waits up to six 200 ms retries for `avc_recv()` to wake the waitqueue. `avc_recv()` routes remote-control changed notifications to input handling or copies normal responses into the shared buffer. Tuning branches by model type to DVB-S/S2 vendor QPSK commands or standard DSD payloads for DVB-C/T.

## Dependencies
Depends on FireDTV transport functions `fdtv_read/write/lock`, waitqueues, mutexes, CRC32, workqueues, DVB frontend property enums, DiSEqC command types, and `firedtv.h`.

## Integration Points
Frontend tuning in `firedtv-fe.c`, demux PID updates in `firedtv-dvb.c`, CI ioctls in `firedtv-ci.c`, remote-control re-registration, and FireWire CMP setup all route through this file.

## Risks
Several FIXME comments note missing response validation. CA object parsing trusts response lengths in places. The shared `avc_data` buffer requires strict mutex discipline. CMP resource allocation is incomplete and uses retry-limited compare-swap loops.

## Test/Build Signals
Build as part of `CONFIG_DVB_FIREDTV`. Runtime tests should verify FCP command/response matching, timeout handling, model-specific tune command payloads, PID updates, CA PMT conversion and CRC, remote-control notifications, and CMP establish/break behavior.
