# Research: sources/gcc/libgfortran/io/size_from_kind.c

## Purpose
Provides tiny helper functions that map a Fortran real or complex kind value to the runtime storage size used by libgfortran.

## Important APIs/Data Structures
- `size_from_real_kind(int kind)`: returns `sizeof(GFC_REAL_n)` for supported real kinds, otherwise falls back to returning `kind`.
- `size_from_complex_kind(int kind)`: returns `sizeof(GFC_COMPLEX_n)` for supported complex kinds, otherwise falls back to `2 * kind`.
- These functions use only compile-time type macros from `io.h`; no additional runtime structures are needed.

## Control Flow
- Each function is a straight `switch` on the kind number.
- For enabled kinds, the function returns the actual host storage size of the corresponding runtime type.
- For unsupported or unknown kinds, the fallback preserves legacy assumptions: real size defaults to the kind value, complex size defaults to twice the kind.

## Dependencies
- `io.h` provides the `GFC_REAL_*` and `GFC_COMPLEX_*` type aliases and conditional feature macros.

## Integration Points
- Used by higher-level I/O code such as namelist reading in `list_read.c` when translating kind metadata into byte counts.
- Helps decouple callers from hard-coded size assumptions on platforms where host storage size and kind value are not trivially identical.

## Risks
- The fallback behavior is pragmatic rather than authoritative; if a new kind is introduced without updating this file, callers may get plausible but wrong sizes.
- The functions assume the macro/type matrix in `io.h` correctly reflects the configured target runtime.

## Test/Build Signals
- Entire behavior is compile-time-configuration sensitive through `HAVE_GFC_REAL_*` and `HAVE_GFC_COMPLEX_*`.
- Small surface area makes this easy to overlook, but callers depend on it for correct byte sizing in kind-dependent paths.
- No tests were run here; size validation is typically indirect through successful I/O on nondefault kinds.
