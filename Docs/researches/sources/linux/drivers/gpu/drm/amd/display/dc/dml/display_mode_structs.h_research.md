# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/display_mode_structs.h

## Purpose
This header defines the shared C data model for the Display Mode Library. It describes SoC bounding boxes, IP capabilities, display pipe inputs, request/DLG intermediate values, and hardware register output structures used by DML validation and register programming.

## Important APIs/data structures
The header provides typedef aliases for `_vcs_dpi_*` structs and defines groups of structures:

- Global calculation summaries: `Watermarks`, `Latencies`, `DmlPipe`, and `SOCParametersList`.
- Bounding boxes: `_vcs_dpi_voltage_scaling_st`, `_vcs_dpi_soc_bounding_box_st`, and `_vcs_dpi_ip_params_st`.
- Pipe inputs: source, output, scaler ratio/depth, scaler taps, destination timing, clocks/config, and `display_e2e_pipe_params_st`.
- Request/DLG parameters: data RQ misc/sizing/DLG structs and combined luma/chroma request structs.
- Register outputs: `display_dlg_regs_st`, `display_ttu_regs_st`, `display_data_rq_regs_st`, and `display_rq_regs_st`.
- System/arbiter inputs: `display_dlg_sys_params_st` and `display_arb_params_st`.

## Control flow
There is no executable flow. The struct layout defines how data moves through the DML pipeline: resource code populates `display_e2e_pipe_params_st`; VBA code fills or reads SoC/IP and pipe fields; DCN32 request/DLG code packs DLG, TTU, and RQ register structs from calculated values.

## Dependencies
The header includes `dc_features.h` for constants such as voltage-state dimensions and `display_mode_enums.h` for format, tiling, ODM, rotation, prefetch, and policy enums. It also depends on `bool` availability from the surrounding kernel/display headers.

## Integration points
This is a central integration point for every file in this work item. DCN321/DCN35/DCN351 FPU files instantiate and mutate SoC/IP structs from this header. `display_mode_lib.h` embeds these structs in `display_mode_lib`. `display_rq_dlg_calc_32.c` consumes pipe/source/destination/clock structs and writes register structs.

## Risks
The structs are broad, mutable, and unit-heavy. Fields mix bytes, kbytes, bits, MHz, MTS, microseconds, lines, fixed-point register encodings, and enum-as-int values. Many fields are copied by value between global defaults, `dc->dml`, current-state DML, and DML2 overrides, so layout or semantic changes have large blast radius.

## Test/build signals
Compilation catches missing fields and type mismatches across DML versions. Functional signals come from bandwidth validation, DML register generation, mode-set success, underflow avoidance, power-state transitions, and debug logging that prints nested pipe and support fields.
