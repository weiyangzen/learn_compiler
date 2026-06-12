# Research: sources/linux/drivers/gpu/drm/xe/xe_vsec.h

## Purpose
`xe_vsec.h` declares Xe VSEC initialization and PMT telemetry read hooks.

## Important APIs/data structures
- Declares `xe_vsec_init(struct xe_device *xe)`.
- Declares `xe_pmt_telem_read(struct device *dev, u32 guid, u64 *data, loff_t user_offset, u32 count)`.
- Forward declares `struct device` and `struct xe_device`; includes `<linux/types.h>`.

## Control flow
- No implementation. VSEC initialization is called during device setup; telemetry reads are callback-driven by the Intel PMT/VSEC stack.

## Dependencies
- Depends on Linux fixed-width types and device/Xe forward declarations.
- Implementation requires Intel VSEC and Xe PM/runtime/MMIO support.

## Integration points
- Included by `xe_vsec.c` and device initialization code that registers VSEC capabilities.
- Telemetry prototype matches the callback assigned to `struct pmt_callbacks`.

## Risks
- Signature changes must remain compatible with Intel PMT callback expectations.
- Consumers need to handle platform no-op initialization and telemetry read error codes.

## Test/build signals
- Header guard `_XE_VSEC_H_` protects inclusion.
- Build validates availability of `u32`, `u64`, and `loff_t` through included Linux types.
