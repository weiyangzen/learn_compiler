# Research: sources/linux/drivers/gpu/drm/xe/xe_vsec.c

## Purpose
`xe_vsec.c` registers Intel VSEC/PMT auxiliary capabilities for supported Xe platforms and implements Battlemage telemetry reads through the SoC telemetry remapper.

## Important APIs/data structures
- Public APIs are `xe_vsec_init()` and `xe_pmt_telem_read()`.
- Static VSEC descriptors `bmg_telemetry` and `bmg_crashlog` describe Battlemage telemetry/crashlog discovery headers.
- `xe_vsec_info[]` maps platform capability bits and headers; `xe_pmt_cb` supplies the telemetry read callback.
- GUID decoding uses bitfields for telemetry iteration, segment, SOC SKU, device ID, capability type, and record ID.

## Control flow
- `xe_vsec_init()` maps the Xe platform to a VSEC descriptor, installs PMT callbacks for Battlemage, and calls `intel_vsec_register()` with device-managed cleanup handled by the VSEC core.
- `xe_pmt_telem_read()` decodes the PMT GUID into a remapper memory-region index and offset, takes `xe->pmt.lock`, verifies telemetry remapper support and active runtime PM, programs the remapper index, copies MMIO telemetry bytes, and releases runtime PM.
- `xe_guid_decode()` rejects non-BMG device IDs and invalid capability/record combinations, then returns region indices and offsets for PUNIT/OOBMSM telemetry, watcher, or crashlog records.

## Dependencies
- Uses Linux Intel VSEC framework, module namespace import, mutex cleanup guards, PCI/device types, runtime PM helpers, Xe MMIO register base, platform types, and PMT register offsets.
- Depends on a `soc_remapper.set_telem_region` callback in `struct xe_device`.

## Integration points
- Registered during device initialization so Intel VSEC auxiliary drivers can expose telemetry/crashlog data.
- `xe_pmt_telem_read()` is called by PMT/VSEC consumers rather than DRM ioctls.

## Risks
- GUID decoding is Battlemage-specific and hard-codes BMG PMT layout; new platforms need new descriptors and decode logic.
- Telemetry read returns `-ENODATA` if the device is not runtime-PM active, so users can see transient read failures.
- MMIO copy length and user offset are trusted from the PMT framework; bounds depend on VSEC discovery metadata.
- Remapper programming is serialized by `xe->pmt.lock`.

## Test/build signals
- File is GPL-2.0 and imports `INTEL_VSEC` namespace.
- Unsupported platforms quietly return from `xe_vsec_init()`.
- Error returns from GUID decode, runtime PM, or missing remapper provide observable failure signals.
