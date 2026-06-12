# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen4_tl.h

## Purpose
This header defines the on-device telemetry data layout for generation-4 devices and the constants used to interpret and aggregate that data.

## Important APIs/Data Structures
- Aggregation/timing constants such as `ADF_GEN4_CPP_NS_PER_CYCLE`, `ADF_GEN4_TL_MAX_AGGR_TIME_MS`, and `ADF_GEN4_TL_NUM_HIST_BUFFS`.
- `struct adf_gen4_tl_slice_data_regs`
- `struct adf_gen4_tl_device_data_regs`
- `struct adf_gen4_tl_ring_pair_data_regs`
- `struct adf_gen4_tl_layout`
- Size/offset macros like `ADF_GEN4_TL_LAYOUT_SZ` and `ADF_GEN4_TL_MSG_CNT_OFF`.
- `adf_gen4_init_tl_data()` under `CONFIG_DEBUG_FS`.

## Control Flow
The header is descriptive rather than procedural. The structures encode the firmware-populated binary layout that telemetry readers traverse.

## Dependencies
It includes standard kernel type headers and forward-declares `struct adf_tl_hw_data`.

## Integration Points
This layout is consumed directly by `adf_gen4_tl.c` to define debug counters and by generic telemetry infrastructure that reads the shared buffer and tracks historic samples.

## Risks
The header assumes a fixed telemetry binary layout, maximum slice count, and maximum simultaneously monitored ring pairs. Firmware changes would require this structure definition to be kept in sync or all derived offsets would become invalid.

## Test/Build Signals
The use of `offsetof()`-derived message-count offsets and explicit structure sizes shows the layout is intended for binary interoperability. Functional validation is the ability of telemetry tooling to decode the buffer without misalignment.
