# Research: sources/linux/drivers/hwmon/occ/p9_sbe.c

## Purpose
This file implements the POWER9/POWER10 OCC transport over SBE FIFO on an FSI bus. It submits OCC commands through the FSI OCC layer, retries checksum failures, captures SBE FFDC error data, exposes FFDC through a binary sysfs file, and uses the common OCC hwmon core for sensor handling.

## Important APIs/data structures
- `struct p9_sbe_occ` embeds `struct occ` and stores SBE error state, FFDC buffer metadata, a mutex protecting FFDC, and the parent SBE device.
- `ffdc_read()` exposes captured FFDC bytes through a read-only binary sysfs attribute and clears the pending error after all data is read.
- `p9_sbe_occ_save_ffdc()` allocates/resizes the FFDC buffer and records a single pending SBE error payload.
- `p9_sbe_occ_send_cmd()` calls `fsi_occ_submit()`, retries `-EBADE` checksum failures, records FFDC responses, and maps OCC return statuses to Linux errors.
- `p9_sbe_occ_probe()` initializes common OCC fields and creates the FFDC bin file after successful setup.

## Control flow
Probe allocates transport state, initializes the FFDC lock, records the parent SBE device, fills `struct occ` fields, and calls `occ_setup()`. The common core invokes `p9_sbe_occ_send_cmd()` for polling or control commands. On transport errors with response data, the driver saves FFDC and notifies sysfs readers; otherwise it retries checksum errors a bounded number of times and then maps the OCC return status. Remove deletes the FFDC file, shuts down OCC common state, and frees the FFDC buffer.

## Dependencies
The file depends on platform devices, OF matching, FSI OCC APIs, sysfs binary attributes, mutexes, kvmalloc/kvfree, memory buffer reads, and `common.h`.

## Integration points
It binds compatibles `ibm,p9-occ-hwmon` and `ibm,p10-occ-hwmon` as a platform driver named `occ-hwmon`. It shares all sensor parsing and hwmon registration with `common.c` and adds a transport-specific `ffdc` binary sysfs file on the bus device.

## Risks
Only one pending FFDC payload is stored at a time; additional errors before userspace reads the file do not replace it. Probe maps `-ESHUTDOWN` to `-ENODEV` to avoid noisy host-shutdown failures, so diagnostics depend on context. Response length is controlled by `fsi_occ_submit()` and FFDC save paths, making correct buffer length handling important.

## Test/build signals
Build signals require `FSI_OCC`, platform, sysfs, and common OCC symbols. Runtime signals include successful `fsi_occ_submit()` polling, checksum retry behavior on `-EBADE`, FFDC sysfs notification and readable binary data on SBE errors, hwmon attributes appearing after common setup, and clean FFDC removal/freeing on driver removal.
