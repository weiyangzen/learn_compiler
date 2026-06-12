# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmsch_v3_0.h

## Purpose
This header defines the MMSCH 3.0 initialization table format for VCN media engines and macros for emitting firmware register commands.

## Important APIs/Data Structures
It includes `amdgpu_vcn.h`, defines major/minor version 3.0, and sets `MMSCH_V3_0_VCN_INSTANCES` to 2. `mmsch_v3_0_table_info` describes per-instance table status/offset/size, and `mmsch_v3_0_init_header` stores version, total size, and two instance entries. Command structs cover direct write, read-modify-write, polling, indirect write, and end.

## Control Flow
The `MMSCH_V3_0_INSERT_*` macros directly populate caller-local command structs, copy them to `table_loc`, advance `table_loc` by `size_dw`, and increase `table_size`. `MMSCH_V3_0_INSERT_END()` copies the caller-provided `end` command marker.

## Dependencies
The header depends on `amdgpu_vcn.h` and on caller scope providing `size`, `size_dw`, `table_loc`, `table_size`, and command structs named by the macros.

## Integration Points
VCN initialization code builds MMSCH v3 command streams using these macros, then passes the table to firmware for engine initialization. The table header is the coordination point for two VCN instances.

## Risks
The macro API is fragile because it relies on exact local variable names and has no table-size validation. The header reuses generic command enum names also used by other MMSCH versions, so include order and version-specific scope must be managed. Firmware ABI compatibility depends on struct size, bitfield layout, and dword alignment.

## Test/Build Signals
Build coverage comes from compiling VCN/MMSCH v3 table-generation code. Runtime signals include `init_status` transitions for each VCN instance and successful firmware execution of direct write, poll, read-modify-write, and end commands.
