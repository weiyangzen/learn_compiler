# Research: sources/linux/drivers/media/platform/qcom/iris/iris_platform_common.h

## Purpose
This header is the shared platform contract for the Qualcomm Iris video driver. It defines generic SoC limits, clock and power-domain identifiers, firmware capability descriptors, bandwidth tables, and the central `struct iris_platform_data` consumed by probe, power, V4L2 setup, HFI command setup, and VPU buffer sizing.

## Important APIs/data structures
Key data structures include `struct iris_platform_data`, `struct platform_inst_caps`, `struct platform_inst_fw_cap`, `struct bw_info`, `struct iris_core_power`, `struct iris_inst_power`, `struct tz_cp_config`, and `struct ubwc_config_data`. The `platform_inst_fw_cap_type` enum maps abstract driver capabilities such as codec profiles, levels, bitrate, QP ranges, rotation, flips, drain/DRC related properties, and buffer host counts to firmware HFI property IDs.

## Control flow
There is no executable control flow. Static platform data in generation-specific files populates this schema, then runtime code dispatches through function pointers such as `init_hfi_command_ops`, `get_instance`, `get_vpu_buffer_size`, `vpu_ops`, and `set_preset_registers`.

## Dependencies
The header depends on Linux bit helpers and `iris_buffer.h`. It forward-declares `iris_core` and `iris_inst` to avoid pulling the full instance/core graph into every platform file.

## Integration points
`iris_probe.c` selects exported platform data through OF match entries. `iris_power.c`, `iris_resources.c`, `iris_vdec.c`, `iris_venc.c`, `iris_vb2.c`, and `iris_vpu_buffer.c` read limits, tables, and function pointers from `core->iris_platform_data`.

## Risks
Because this structure is broad, new fields must be initialized for every exported platform or guarded by size/NULL checks. Capability table IDs, flags, and HFI IDs must stay aligned with the active HFI generation.

## Test/build signals
Build coverage should catch missing struct fields and enum references. Runtime validation needs platform probe, stream-on, format negotiation, and capability/control tests across Gen1 and Gen2/3/4 SoCs.
