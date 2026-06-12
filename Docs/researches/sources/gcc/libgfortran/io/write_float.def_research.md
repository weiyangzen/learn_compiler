# Research: sources/gcc/libgfortran/io/write_float.def

## Purpose
`write_float.def` contains the core floating-point formatting engine used by `write.c`. It converts runtime values plus Fortran edit-descriptor metadata into final text for `F`, `E`, `D`, `EN`, `ES`, and `G` output, including rounding, exponent shaping, zero/sign handling, and infinity/NaN rendering.

## Important APIs/data structures
- `calculate_sign`, `determine_precision`, `determine_en_precision`: policy helpers driven by `st_parameter_dt` and `fnode`.
- `build_float_string`: assembles the final printable representation from a normalized scientific/fixed buffer.
- `build_infnan_string`: special-case output for non-finite values.
- `get_float_string`: public entry within the translation unit; dispatches by real kind and format family.
- Macro families `DTOA`, `FDTOA`, `EN_PREC`, `FORMAT_FLOAT`: generate kind-specific formatting logic and adapt host/quadmath APIs.
- Kind-specific helpers `calculate_exp_<kind>` and `gfor_strfromf128`.

## Control flow
- Precision is derived first, with special compensation for scale factor and for explicit runtime rounding modes that need guard digits.
- `FORMAT_FLOAT` reads the concrete real value, classifies non-finite and zero cases, and for `FMT_G` decides whether output should behave like `F` or `E`.
- Host formatting functions (`snprintf`, `quadmath_snprintf`, `strfromf128`, or Power IEEE128 wrappers) produce a canonical intermediate string.
- `build_float_string` then reparses that intermediate form, repositions the decimal point, adjusts exponents, applies Fortran rounding semantics, computes field padding, and writes the final exponent/sign layout.
- Non-finite values bypass normal assembly and go through `build_infnan_string`.

## Dependencies
- Included directly into `write.c`; it expects local macros/functions such as `star_fill` and `memcpy4` to exist there.
- Uses `config.h`, `st_parameter_dt`, `fnode`, `compile_options`, `options`, and enum constants from the surrounding runtime headers.
- Depends on target availability of long double, `_Float128`, quadmath, IEC 60559 `strfromf128`, and Power IEEE128 support macros.

## Integration points
- `write.c` calls `get_precision`, `get_float_string`, and `calculate_sign` indirectly through the shared translation unit.
- Descriptor defaults from `write.c` feed this file, especially for list-directed real and complex output.
- Build-system kind detection and overrides affect which `DTOA2Q`/`FDTOA2Q` branches are compiled.

## Risks
- The algorithm is sensitive to edge cases around ties, scale-factor compensation, exponent-width overflow, and values near `G`/`EN` switching thresholds.
- It deliberately reinterprets host-formatted text, so portability depends on the host `snprintf` family conforming closely enough to expected exponent syntax.
- `_Float128` support is split across multiple implementation strategies, raising platform-specific drift risk.
- Width-zero and `DEFAULT_WIDTH` paths are special enough that regressions may only appear under DEC-compatible or list-directed modes.

## Test/build signals
- Many `#ifdef` branches indicate the file is validated mainly by cross-target build coverage and floating-format regression suites.
- The dense comments around `EN` and `G` formatting document intended standards behavior, which is a strong signal that conformance tests likely exist elsewhere.
- A successful build requires the active target’s real-kind macros and formatting backends to agree with the kind map established in generated headers.
