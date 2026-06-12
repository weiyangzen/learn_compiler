# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_lib_defines.h

## Purpose

`display_mode_lib_defines.h` supplies compile-time feature constants, fixed DML sizing macros, debug knobs, timing constants, and scalar typedefs for the DML 2.0 core.

## Important APIs/Data Structures

- Feature macros enable standalone DML, VM, host VM, DWB, and fixed array counts such as `DCN_DML__NUM_PLANE`, `DCN_DML__NUM_CURSOR`, and `DCN_DML__NUM_PWR_STATE`.
- DML algorithm constants include minimum vstartup, ARB-to-RET delay, minimum DCFCLK factor, and maximum prefetch vertical ratios.
- `__DML_NUM_PLANES__`, `__DML_NUM_CURSORS__`, `__DML_NUM_DMB__`, `__DML_PIPE_NO_PLANE__`, and `__DML_MAX_STATE_ARRAY_SIZE__` are the array and sentinel constants used by core structs and helpers.
- `dml_int_t`, `dml_uint_t`, `dml_float_t`, and `dml_bool_t` define the scalar vocabulary used throughout DML 2.0.

## Control Flow

The file has no runtime control flow. Preprocessor flow defines DML capability macros, includes dependency/logging/assertion headers, defines algorithm constants and array sizes, then declares scalar typedefs.

## Dependencies

It includes `dml_depedencies.h`, `dml_logging.h`, and `dml_assert.h`. The typedef for `dml_bool_t` depends on C `bool` being visible through the dependency headers. Downstream headers such as `display_mode_core_structs.h` rely on this file for all DML scalar types and array sizing.

## Integration Points

Every listed DML 2.0 core header and C file ultimately depends on these definitions. The array-size macros determine the dimensions of display configuration arrays, mode support arrays, programming arrays, and scratch arrays. The debug and inline-check macros control diagnostic and assertion behavior in the DML calculation code.

## Risks

Changing fixed sizes such as `DCN_DML__NUM_PLANE` or `DCN_DML__NUM_PWR_STATE` affects many structs at once and can break ABI assumptions or stack/scratch sizing.

`__DML_VBA_DEBUG__` is enabled in this header, so builds that route `dml_print` to real logging may produce substantial diagnostic output from code guarded by that macro.

The scalar typedefs intentionally use `double` for `dml_float_t` and `bool` for `dml_bool_t`; changing either would alter struct layout and calculation precision.

## Test/Build Signals

The main build signal is successful compilation of all DML 2.0 sources that depend on the typedefs and macros. Regression signals should include identical mode support decisions and register outputs after any macro change, especially for maximum-plane and maximum-state configurations where array dimensions matter.
