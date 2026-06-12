# Research: sources/linux/include/linux/zstd_errors.h

## Purpose
This header declares the zstd error-code enum and error-string lookup API used by the kernel zstd wrapper. It mirrors the upstream zstd error namespace while documenting which numeric values are stable enough to rely on.

## Important APIs/Data Structures
Visibility macros include `ZSTDERRORLIB_VISIBLE`, `ZSTDERRORLIB_HIDDEN`, and `ZSTDERRORLIB_API`. `typedef enum ZSTD_ErrorCode` lists zstd error categories such as no error, generic failure, unknown prefix, unsupported version or frame parameters, window-too-large, corruption and checksum failures, dictionary errors, unsupported or out-of-bound parameters, table/symbol-size problems, stage/init errors, memory and workspace failures, destination/source buffer errors, and no-forward-progress cases. Values below 100 are documented as stable, while later entries such as seekable I/O and external sequence errors are explicitly unstable. `ZSTD_getErrorString()` maps an enum code to a string.

## Control Flow
There is no runtime control flow in the header beyond declarations. zstd functions elsewhere return values that can be converted to `ZSTD_ErrorCode`; callers use wrapper helpers from `linux/zstd.h` or the declared string function to classify or present failures.

## Dependencies
The header is standalone and uses compiler feature checks for GCC visibility attributes, excluding MinGW from the hidden-visibility attribute path. It is included by `linux/zstd.h`, which aliases `ZSTD_ErrorCode` to `zstd_error_code`.

## Integration Points
The enum is the shared error vocabulary between upstream-derived zstd code and kernel wrapper users. Kernel-facing helpers such as `zstd_get_error_code()` and `zstd_get_error_name()` depend on these values and names. Diagnostics can call `ZSTD_getErrorString()` when they already have a `ZSTD_ErrorCode`.

## Risks
The header warns not to rely on numeric values for library versions before v1.3.1 and to treat only values below 100 as stable. Code should prefer enum names and `ZSTD_isError()`-style checks over direct numeric comparisons. Dynamic linking is noted as not officially supported for this API, so assumptions from userspace shared-library zstd may not apply. `ZSTD_error_maxCode` is a sentinel and must not be used as a real error.

## Test/Build Signals
Build signals include compilation with GCC visibility support and inclusion through `linux/zstd.h`. Runtime signals include mapping representative error codes to strings, verifying wrapper conversion from encoded size results to enum codes, and tests that avoid depending on unstable numeric values above the documented stable range.
