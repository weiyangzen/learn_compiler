# Research: sources/linux/include/trace/events/siox.h

## Purpose
This header defines tracepoints for SIOX bus data exchange. It records bytes written to SIOX devices and bytes read back from them, including bus/device identity and status-clean information.

## Important APIs/data structures
The generated APIs are `trace_siox_set_data()` and `trace_siox_get_data()`. Both take `struct siox_master *`, `struct siox_device *`, device number, and a buffer offset. `siox_get_data` additionally records a `status_clean` byte. Dynamic arrays copy `sdevice->inbytes` or `sdevice->outbytes` from `smaster->buf + bufoffset`.

## Control flow
SIOX controller code calls `siox_set_data` when preparing outgoing device data and `siox_get_data` when collecting incoming data. The tracepoint snapshots the relevant slice of the master's shared transfer buffer and prints it as a hex byte sequence.

## Dependencies
The header includes `<linux/tracepoint.h>` and relies on SIOX core declarations being visible at inclusion/use sites. It assumes `smaster->buf` contains at least `bufoffset + inbytes/outbytes` valid bytes at the tracepoint call.

## Integration points
The events integrate with SIOX bus drivers and standard Linux tracing. They expose a compact `siox-<bus>-<device>` record that can be correlated with device transfer scheduling and status handling.

## Risks
The dynamic copy is only as safe as the caller's buffer bounds and device byte counts. Tracing bus payload bytes can expose device data. The file lacks an SPDX line in the shown header body, so license/header consistency should be checked if this file is edited.

## Test/build signals
Build signals are successful generation of `trace_siox_set_data` and `trace_siox_get_data`. Runtime signals include hex dumps whose byte counts match `inbytes` and `outbytes`, and status-clean values on read traces that match SIOX core status handling.
