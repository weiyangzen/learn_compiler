# Research: sources/gcc/libgcobol/libgcobol.h

## Purpose
`libgcobol.h` is the small-but-critical declaration surface shared between the GCC COBOL frontend and the `libgcobol` runtime. Its main role is to pin down the runtime ABI for helper functions that the compiler emits as explicit `GENERIC` calls, plus a few cross-module declarations used inside the library itself.

## Important APIs/data structures
- `massert(p)` routes allocation failures through `__gg__mabort()` and then `abort()` to satisfy static analysis and make failure non-returning.
- Numeric conversion APIs: `__gg__power_of_ten`, `__gg__dirty_to_binary_source`, `__gg__dirty_to_binary`, `__gg__binary_value_from_field`, `__gg__binary_value_from_qualified_field`, `__gg__float128_from_location`, `__gg__float128_from_qualified_field`, `__gg__integer_from_qualified_field`.
- Field writeback APIs: `__gg__int128_to_field`, `__gg__float128_to_field`, `__gg__int128_to_qualified_field`, `__gg__float128_to_qualified_field`, `__gg__double_to_target`, `__gg__adjust_dest_size`.
- Comparison and encoding APIs: `__gg__compare_2`, `__gg__convert_encoding`, `__gg__convert_encoding_length`, `__gg__field_from_string`, `__gg__current_collation`.
- Allocation/utility APIs: `__gg__realloc_if_necessary`, `__gg__memdup`, `__gg__set_exception_file`, `__gg__abort`, `__gg__fc_char`.
- Locale/time helpers: `__gg__get_decimal_separator`, `__gg__get_decimal_point`, `__gg__get_default_currency_string`, `__gg__clock_gettime`.
- `struct cbl_timespec` is a runtime-owned, portability-oriented timestamp struct with `time_t tv_sec` and `long tv_nsec`.
- `enum { width_of_utf32 = 4 }` hardcodes a UTF-32 code-unit width assumption for callers.

## Control flow
This file contains declarations only. Runtime control flow starts in frontend-generated calls, crosses the `extern "C"` ABI boundary into libgcobol implementations, then often flows onward into field/charmap/file helpers declared in other headers. `massert` is the only inline behavior: failed predicates immediately terminate.

## Dependencies
- Relies on types defined elsewhere, notably `cblc_field_t`, `cblc_file_t`, `cbl_encoding_t`, `cbl_round_t`, and `GCOB_FP128`.
- Assumes C/C++ interop compatibility because many functions are declared with `extern "C"`.
- Uses standard `time_t`, `size_t`, and `uint64_t`-class types through included transitive headers.

## Integration points
- The GCC COBOL frontend must match every signature exactly; comments explicitly note there is no checking mechanism across the call boundary.
- Runtime modules such as numeric conversion, encoding conversion, string formatting, and exception/file handling all hang off this declaration hub.
- POSIX shims and other library code can include this file when they need shared helper declarations.

## Risks
- ABI drift is the primary risk: a changed parameter type, struct layout, enum width, or return type will silently break compiler/runtime interoperability.
- `extern "C"` declarations hide C++ type-system protections; mismatches can compile but fail at runtime.
- `width_of_utf32 = 4` is a portability assumption that must stay aligned with code using UTF-32 buffers.

## Test/build signals
- Build success is only a weak signal here because callers and callees may both compile despite incompatible assumptions.
- Stronger validation comes from integration tests that exercise frontend-emitted helpers, numeric conversions, qualified field writes, and exception paths.
- Any compiler or runtime change touching the referenced types should trigger ABI-focused rebuilds and regression testing.
