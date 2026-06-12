# Research: sources/gcc/libgfortran/intrinsics/string_intrinsics_inc.c

## Purpose
Template body that defines the actual string helper routines used to implement many Fortran character intrinsics for a caller-selected character type.

## Important APIs and Data Structures
- Exported helpers include `concat_string`, `adjustl`, `adjustr`, `string_index`, `string_scan`, `string_verify`, `string_trim`, `string_minmax`, `string_split`, and `compare_string`.
- `zero_length_string` provides a stable address for zero-length return values.
- Template macros `CHARTYPE`, `SUFFIX`, `MEMSET`, and `MEMCMP` let one source generate both default and kind-4 character implementations.

## Control Flow
The template first renames all symbols through `SUFFIX`, then emits prototypes and function bodies. Core routines are mostly linear scans: `compare_string` applies blank-padding semantics, `concat_string` copies and pads, `string_len_trim` scans backward with an optimized long-word fast path for default characters, `adjustl`/`adjustr` shift blanks, `string_index`/`scan`/`verify` perform forward or backward searches, `string_minmax` walks a varargs list and chooses the lexicographic extreme, and `string_split` validates `POS` and finds the next delimiter based on `BACK`.

## Dependencies
- Macro-provided memory primitives and type aliases from the including file.
- libgfortran runtime utilities such as `xmallocarray` and `runtime_error`.
- Varargs support for `string_minmax`.

## Integration Points
This template is included from `string_intrinsics.c`, which chooses the concrete character type and symbol suffix. The frontend relies on the emitted helper names rather than using C library string functions directly because Fortran blank-padding and optional-argument semantics differ from C strings.

## Risks
- The optimized `string_len_trim` path uses word-sized aliasing and alignment assumptions; although written carefully, it is the most architecture-sensitive code in the file.
- `string_minmax` trusts the caller’s varargs layout and nullability contract.
- `string_split` raises runtime errors for invalid `POS`, so frontend and caller conformance matter for avoiding hard failures.

## Test/Build Signals
This file is best exercised through the instantiated symbol families. Important cases are zero-length returns, trailing-blank semantics, backward searches, invalid `POS` diagnostics, and identical behavior between `char` and `char4` variants apart from element width.
