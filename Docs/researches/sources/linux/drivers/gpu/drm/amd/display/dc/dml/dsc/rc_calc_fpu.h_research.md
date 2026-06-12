# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dsc/rc_calc_fpu.h

## Purpose
This header defines the DSC rate-control parameter data model and declares the floating-point RC calculation function used by AMD display code.

## Important APIs/Data Structures
- `QP_SET_SIZE` is 15, matching DSC RC range table length.
- `typedef int qp_set[QP_SET_SIZE]` defines the fixed-size QP and offset arrays.
- `struct rc_params` stores quantization increment limits, fullness/transmit/line offsets, flatness QP fields, QP min/max arrays, range offset array, fixed RC model values, target offsets, and 14 buffer thresholds.
- `enum colour_mode` distinguishes RGB/444, 444 YUV/simple 422, native 422, and native 420.
- `enum bits_per_comp` supports 8, 10, and 12 bpc.
- `enum max_min` selects min or max QP tables.
- `struct qp_entry` and `typedef struct qp_entry qp_table[]` define the table row shape used by `qp_tables.h`.
- `_do_calc_rc_params()` is the exported calculation entry point.

## Control Flow
The header has no executable flow. It provides the types consumed by `qp_tables.h` and the function contract implemented by `rc_calc_fpu.c`.

## Dependencies
- Includes `os_types.h` for basic AMD/kernel types and `bool`.
- Includes `<drm/display/drm_dsc.h>` for DRM DSC-related type context; the API uses `u16 drm_bpp`.
- Consumers that include `qp_tables.h` must include this header first so `qp_table` is defined.

## Integration Points
- DSC setup code uses `_do_calc_rc_params()` to populate `struct rc_params` before programming DSC/PPS fields.
- `qp_tables.h` relies on the `qp_set`, `qp_entry`, and `qp_table` definitions from this header.
- The color-mode and bpc enums must stay aligned with the table names selected in `rc_calc_fpu.c`.

## Risks
- The API exposes raw arrays; callers must pass valid `struct rc_params` storage and treat all 15 entries consistently.
- Only 8/10/12 bpc are represented; unsupported depths require new enum values, formulas, and tables.
- The function name begins with an underscore and is not self-documenting as a public API, but it is declared for external use.
- The parameter spelling `is_navite_422_or_420` in the declaration is typoed; changing it is source-compatible in C prototypes but may disrupt grep-based tooling and documentation.

## Test/Build Signals
- Build success validates enum/table/function declaration alignment.
- Tests should assert that `_do_calc_rc_params()` fills every `rc_params` field for supported color modes and bit depths.
- Boundary tests around `drm_bpp`, slice dimensions, and DSC minor version are important because the implementation uses table indexing and piecewise formulas.
