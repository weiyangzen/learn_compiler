# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core.h

## Purpose

`display_mode_core.h` declares the public entry points for the legacy DML 2.0 display mode core. It exposes mode support, partial support, mode programming, return-bandwidth helpers, row-height helpers, phantom-pipe detection, and a large set of generated-style getters for computed global and per-surface results.

## Important APIs/Data Structures

- `dml_core_mode_support()`, `dml_core_mode_support_partial()`, and `dml_core_mode_programming()` are the core calculation entry points operating on `struct display_mode_lib_st`.
- `dml_mode_support()`, `dml_mode_programming()`, and `dml_mode_support_ex()` are wrapper-style APIs that accept a state index and `struct dml_display_cfg_st`.
- `dml_core_get_row_heights()` reports DPTE and metadata row heights for a surface format, tiling mode, scan direction, pitch, and GPUVM page size.
- `dml_get_return_bw_mbps_vm_only()` and `dml_get_return_bw_mbps()` calculate available return bandwidth from SOC bounding-box and clock inputs.
- The `dml_get_var_decl` and `dml_get_per_surface_var_decl` macros declare many typed getters for watermarks, clocks, bandwidth, prefetch timing, DLG/TTU values, request sizes, DET sizing, DCC block sizing, MALL sizing, and PTE metadata.
- The file depends on `display_mode_core_structs.h` for all DML scalar typedefs, enums, and structs used by the signatures.

## Control Flow

This header has no runtime control flow. Its preprocessing flow includes `display_mode_core_structs.h`, forward-declares `struct display_mode_lib_st`, declares calculation functions, expands getter-declaration macros, and ends with the include guard. Runtime control flow is determined by the implementation files that define these APIs.

## Dependencies

The declarations depend on the DML 2.0 structure model from `display_mode_core_structs.h`, especially `display_mode_lib_st`, `dml_clk_cfg_st`, `dml_display_cfg_st`, `soc_bounding_box_st`, `dml_mode_support_ex_params_st`, and format/tiling/rotation enums. The prototypes also use both DML typedef booleans (`dml_bool_t`) and C `bool` in `dml_mode_programming()`, so translation units including this header must have the bool type available through the included dependency chain.

## Integration Points

This header is the compile-time contract between DML core implementation and callers that want to validate or program display configurations. Callers provide a populated `display_mode_lib_st` and `dml_display_cfg_st`, then query the computed programming state through the getter family.

The getter declarations integrate with display programming code that needs watermarks, clock requirements, DLG/TTU values, DET allocation, DCC metadata values, and per-surface request geometry after mode programming has run.

## Risks

The getter list is broad and manually macro-generated. A declaration can drift from its implementation or from the struct field it is expected to expose without a type-level link beyond the function name.

The header mixes high-level mode APIs with detailed per-surface register-derived getters, making `display_mode_lib_st` a large implicit state carrier. Callers must respect the order: mode support/programming must populate `mode_lib` before getters are meaningful.

`dml_mode_programming()` has a `call_standalone` `bool` while most of the file uses DML scalar typedefs. Any build-environment change that stops `bool` from being visible will break this header.

## Test/Build Signals

Useful build signals are successful compilation of all implementations that define the declared functions and no missing-symbol link errors for the generated getter family. Runtime validation should check that `dml_mode_support()` and `dml_mode_programming()` populate values consumed by the getters for representative single-plane, multi-plane, DCC, GPUVM, 4:2:0, MALL, and phantom-pipe configurations.
