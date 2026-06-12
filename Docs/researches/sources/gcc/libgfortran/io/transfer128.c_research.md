# Research: sources/gcc/libgfortran/io/transfer128.c

## Purpose
`transfer128.c` is a thin wrapper translation unit that exposes the 128-bit transfer entry points while isolating quadmath linkage. Its main job is to make `REAL(16)` and `COMPLEX(16)` support available without forcing all static links of libgfortran to depend on libquadmath.

## Important APIs/data structures
- Exported entry points: `transfer_real128`, `transfer_real128_write`, `transfer_complex128`, `transfer_complex128_write`.
- Forwarded implementation targets in `transfer.c`: `transfer_real`, `transfer_real_write`, `transfer_complex`, `transfer_complex_write`.
- Conditional compilation gates: `GFC_REAL_16_IS_FLOAT128`, `HAVE_GFC_REAL_17`, `POWER_IEEE128`, `GFC_REAL_17_USE_IEC_60559`, `GFC_REAL_16_USE_IEC_60559`.
- Linkage anchors: the `used` static pointers to `strtoflt128` and `quadmath_snprintf`.

## Control flow
- The whole file is compiled only when 128-bit real support is enabled by the preprocessor guards.
- Each exported function immediately forwards to the generic transfer routine:
  - `transfer_real128` -> `transfer_real`
  - `transfer_real128_write` -> `transfer_real`
  - `transfer_complex128` -> `transfer_complex`
  - `transfer_complex128_write` -> `transfer_complex_write`
- Before those wrappers, the file may create non-weak references to quadmath symbols through `tmp1` and `tmp2`. That does not affect runtime control flow directly; it affects link behavior so static builds include quadmath when these entry points are used.

## Dependencies
- Depends only on `io.h` directly.
- Relies on the generic transfer implementation in `transfer.c` for all runtime semantics.
- Relies on quadmath functions `strtoflt128` and `quadmath_snprintf` being available on the relevant target configurations.

## Integration points
- Compiler-generated code for 128-bit real and complex I/O calls these wrappers rather than the generic entry points.
- Link behavior is the key integration concern: this file’s separate object file ensures the quadmath dependency is demand-driven instead of unconditional.
- The actual data conversion, async behavior, formatting, and record management still happen entirely in `transfer.c`.

## Risks
- The wrappers are mechanically simple, so the main risk is build-system or target-macro drift rather than runtime logic bugs.
- The write wrapper for reals delegates to `transfer_real` rather than `transfer_real_write`; that matches the current generic implementation pattern, but it means any future read/write divergence in the generic API would require revisiting this file.
- Incorrect preprocessor conditions could either omit required 128-bit entry points or introduce unnecessary quadmath linkage on unsupported targets.

## Test/build signals
- The source comment explicitly states the file must remain a separate translation unit for static linkage behavior.
- Coverage should include at least one static-link configuration using 128-bit I/O to validate that quadmath symbols resolve only when these wrappers are linked in.
- Build-matrix coverage across `HAVE_GFC_REAL_17` and IEEE-vs-IBM 128-bit modes matters more than line-level runtime testing because the file’s behavior is mostly compile-time selected.
