# Research: sources/gcc/libvtv/vtv_fail.h

## Purpose
This header declares the public failure-policy interface for VTV. It distinguishes between the non-overridable terminal helper `__vtv_really_fail` and the user-overridable policy hooks `__vtv_verify_fail` / `__vtv_verify_fail_debug`.

## Important APIs/Data Structures
- `__vtv_really_fail(const char*)` is documented as the permanent abort path.
- `__vtv_verify_fail(void **, const void *)` and its debug variant are the customization points a program may override to perform secondary verification or non-fatal policy decisions.

## Control Flow
There is no executable flow in the header, but the comments encode an important contract: if a replacement `__vtv_verify_fail` returns, the runtime assumes secondary verification succeeded and the vptr may be used.

## Dependencies
It depends only on C/C++ linkage and visibility attributes.

## Integration Points
Included by both runtime sources and several tests, it is the seam that allows `replace-fail.cc`, `dlopen.cc`, and `dlopen_mt.cc` to alter failure behavior.

## Risks
- The return-on-success contract is subtle and security-sensitive; an overly permissive replacement hook can deliberately disable VTV's protection.

## Test/Build Signals
The file has no standalone driver. Its practical signal is successful compilation and linkage as a helper translation unit or header in the companion testcase.
