# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/inc/dml2_internal_shared_types.h

## Purpose

This header is the central internal type contract for DML2.1 components. It defines the data exchanged between MCG, DPMM, core, PMO, top-level orchestration, optimization phases, and MCache helpers.

## Important APIs/Data Structures

- MCG types: `struct dml2_mcg_min_clock_table`, `struct dml2_mcg_build_min_clock_table_params_in_out`, and `struct dml2_mcg_instance`.
- DPMM types: `struct dml2_dpmm_map_mode_to_soc_dpm_params_in_out`, `struct dml2_dpmm_map_watermarks_params_in_out`, and `struct dml2_dpmm_instance`.
- Core types: `struct dml2_core_initialize_in_out`, `struct dml2_core_mode_support_result`, `struct dml2_core_mode_support_in_out`, `struct dml2_core_mode_programming_in_out`, `struct dml2_core_instance`, and core scratch structs.
- Optimization state: `struct display_configuation_with_meta` combines a display config, mode-support result, and stage1 through stage5 metadata.
- PMO types: callback parameter structs, strategy masks, `struct dml2_pmo_pstate_strategy`, `struct dml2_pstate_meta`, `struct dml2_pmo_scratch`, `struct dml2_pmo_init_data`, and `struct dml2_pmo_instance`.
- MCache/top types: `struct top_mcache_*_in_out`, optimization phase locals/params, `struct dml2_top_funcs`, and `struct dml2_instance`.

## Control Flow

The header has no executable control flow. Its structure describes the call graph: factories populate component instances with function pointers, top-level code passes `*_in_out` structs through callback tables, PMO optimization uses staged metadata inside `display_configuation_with_meta`, and MCache helpers exchange allocation and programming data through top-level parameter structs.

## Dependencies

It includes `dml2_external_lib_deps.h`, `dml_top_types.h`, and `dml2_core_shared_types.h`. Those headers provide external library primitives, public DML top types, project/options enums, display configuration structs, core internals, and fixed maximums such as `DML2_MAX_PLANES` and `DML2_MAX_DCN_PIPES`.

## Integration Points

Almost every DML2.1 source in this work item depends on this header. `dml2_top_soc15.c` uses the top, optimization, core, DPMM, and MCache structs; `dml2_pmo_dcn4_fams2.c` uses PMO scratch, p-state metadata, and staged display metadata; factories fill component instance structs; public interface code relies on `struct dml2_instance` size and function table layout.

## Risks

This file is a high-blast-radius contract. Field layout changes affect scratch memory, public instance size, factory initialization, and staged optimization semantics. Many arrays are fixed-size and indexed by stream or plane count, so count constants must remain aligned with all producers. Several unions reuse memory for different PMO/core local states, making concurrent or nested callback use unsafe unless call sequencing remains strictly staged. Strategy mask macros assume contiguous enum ranges and sufficient integer width.

## Test/Build Signals

Full DML2.1 build coverage is the primary signal because most sources include this header. Runtime tests should exercise all component callbacks, staged optimization phase transitions, MCache helper flows, and `dml2_get_instance_size_bytes()` allocation. Static checks should watch for enum-range changes that invalidate PMO masks and for new max stream/plane counts that exceed embedded arrays.
