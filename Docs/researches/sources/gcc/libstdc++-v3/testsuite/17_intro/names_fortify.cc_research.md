# Research: sources/gcc/libstdc++-v3/testsuite/17_intro/names_fortify.cc

## Purpose
This variant reruns the identifier-hygiene poisoning from `names.cc` with `_FORTIFY_SOURCE=2` enabled, covering fortified libc header interactions on Linux targets.

## Important APIs/Data Structures
Its only local logic is defining `_FORTIFY_SOURCE` and including `names.cc`, which supplies the actual poison list and aggregate header checks.

## Control Flow
The preprocessor enables fortify mode, then expands `names.cc`; that file sets poison macros and includes headers. Any fortified-header collision causes compile failure.

## Dependencies
Dependencies are Linux-target fortify headers, `names.cc`, and the `no_pch` dg setting.

## Integration Points
It extends the baseline identifier-hygiene test into an environment where libc headers inject additional fortified declarations and macros.

## Risks
Coverage is platform-specific and still limited to the poisoned identifiers in `names.cc`.

## Test/Build Signals
Compile-only signal: // { dg-do compile { target *-*-linux* } }; // { dg-add-options no_pch }.
