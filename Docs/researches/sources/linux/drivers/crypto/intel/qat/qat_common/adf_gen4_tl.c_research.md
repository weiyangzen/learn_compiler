# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen4_tl.c

## Purpose
This file describes the generation-4 telemetry layout to the shared telemetry/debugfs framework. It defines device, slice, and ring-pair counters and installs the layout/offset metadata needed to interpret the telemetry buffer.

## Important APIs/Data Structures
- Counter tables: `dev_counters`, `sl_util_counters`, `sl_exec_counters`, and `rp_counters`.
- Macros that derive register offsets from the gen4 telemetry layout, such as `ADF_GEN4_TL_DEV_REG_OFF()` and `ADF_GEN4_TL_RP_REG_OFF()`.
- `adf_gen4_init_tl_data(struct adf_tl_hw_data *tl_data)`: populates layout sizes, timing conversions, limits, and counter-table pointers.

## Control Flow
There is almost no runtime branching. The file statically defines how each named telemetry metric maps to a byte offset and semantic type, then `adf_gen4_init_tl_data()` copies those pointers and dimensions into the generic telemetry hardware-data structure.

## Dependencies
The file depends on telemetry helper macros and counter-name conventions from `adf_telemetry.h` and `adf_tl_debugfs.h`, plus the layout definitions in `adf_gen4_tl.h`.

## Integration Points
The populated `adf_tl_hw_data` structure is consumed by generic telemetry collection and debugfs reporting code. This file is the generation-specific bridge that lets common telemetry readers interpret the firmware-populated telemetry buffer.

## Risks
All counters are offset-based, so layout drift between firmware and this C description would silently mislabel metrics. Timing and bandwidth conversions also depend on constants like `ADF_GEN4_CPP_NS_PER_CYCLE` and `ADF_GEN4_TL_BW_HW_UNITS_TO_BYTES` remaining accurate.

## Test/Build Signals
The exported initializer is the build-time integration point. Runtime validation is a readable telemetry interface whose metrics move plausibly under load, especially latency, bandwidth, and slice utilization counters.
