# Research: sources/gcc/libstdc++-v3/testsuite/tr1/8_c_compatibility/complex/overloads_int.cc

## Purpose
This run-time TR1 compatibility test targets `<tr1/complex>` coverage.

## Important APIs/Data Structures
Key aliases in the file include `cmplx_f_type = std::complex<float>`, `cmplx_d_type = std::complex<double>`, `cmplx_i_type = std::complex<int>`. Important library-facing types and traits include `VERIFY`. The exercised operations are `arg`, `conj`, `imag`, `norm`, `polar`, `pow`, `real`, `VERIFY`, which identify the exact TR1/TR2 entry points or member functions under test.

## Control Flow
The source is centered on `test01()` with a minimal `main()` that invokes it. runtime validation is expressed through 17 `VERIFY` assertion(s).

## Dependencies
Primary includes are `<tr1/complex>`, `<testsuite_hooks.h>`, `<testsuite_tr1.h>`. The libstdc++ testsuite helpers provide assertion macros and custom allocator fixtures used by this source file.

## Integration Points
This file is wired into the libstdc++ testsuite through DejaGnu comment directives and the conventional test-driver shape used by surrounding conformance tests. Its integration target is the TR1 compatibility/header layer, making namespace exposure, duplicate declaration control, and forwarding declarations the main points of contact.

## Risks
Coverage is intentionally narrow and localized to the named API path, so interactions outside the exercised overloads or trait cases remain untested here.

## Test/Build Signals
- Test mode: `run`.
- Runtime assertions use `VERIFY` from `testsuite_hooks.h`.
