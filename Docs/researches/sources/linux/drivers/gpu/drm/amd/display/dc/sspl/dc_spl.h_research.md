# Research: sources/linux/drivers/gpu/drm/amd/display/dc/sspl/dc_spl.h

## Purpose
This header exposes the public SSPL scaler APIs and black offset constants used by scaler programming.

## Important APIs/Data Structures
- `BLACK_OFFSET_RGB_Y` and `BLACK_OFFSET_CBCR` define black-color offsets used when programming YCbCr scaler black color.
- `spl_calculate_scaler_params(struct spl_in *spl_in, struct spl_out *spl_out)` calculates full scaler programming data.
- `spl_get_number_of_taps(struct spl_in *spl_in, struct spl_out *spl_out)` calculates and writes tap counts only.
- The header includes `dc_spl_types.h` for all public SSPL input/output structures.

## Control Flow
The header has no executable flow. It declares the two public calls implemented in `dc_spl.c`, both wrapped by `SPL_NAMESPACE()` for namespace control.

## Dependencies
It depends on `dc_spl_types.h` and the namespace macro expected by SSPL builds. Callers must allocate and initialize `struct spl_in`, `struct spl_out`, and nested `dscl_prog_data` before invoking the APIs.

## Integration Points
Display Core scaler setup code includes this header to invoke SSPL when `dc->config.use_spl` is enabled. The public APIs populate data later consumed by DSCL register programming code.

## Risks
The header does not express all runtime preconditions, such as required callbacks and valid output storage. Namespace macro changes affect symbol names and linkage. Any signature change must be synchronized with callers and `dc_spl.c`.

## Test/Build Signals
Successful compilation of callers and `dc_spl.c` confirms declaration consistency. Runtime validation should ensure `spl_out->dscl_prog_data` is valid and populated after calls.
