# Research: sources/gcc/libstdc++-v3/testsuite/17_intro/shared_with_static_deps.cc

## Purpose
This link test verifies that a shared object can still be built when it depends on statically linked libgcc/libstdc++, covering the old `--with-pic` vs static-linking regression.

## Important APIs/Data Structures
The local code is minimal: it uses `std::locale::classic()` and streams a line to `std::cout`. The real API under test is the link configuration encoded by the dg options.

## Control Flow
Compilation is straightforward. The meaningful step is linking a `-shared -fPIC` object while also using `-static-libgcc -static-libstdc++`; if the required objects are not PIC-safe or dependency wiring is wrong, the link fails.

## Dependencies
Dependencies are libstdc++ static archives, shared-library support, PIC support, and the iostream/locale runtime pieces.

## Integration Points
It integrates with packaging/build configurations that mix shared outputs with static runtime dependencies.

## Risks
The source itself is tiny; almost all value is in the link mode. Failures can be highly target-specific and may depend on toolchain packaging rather than source semantics.

## Test/Build Signals
Link-only dg signal: // { dg-do link }; // { dg-require-static-libstdcxx "" }; // { dg-require-sharedlib "" }; // { dg-require-effective-target fpic }; // { dg-options "-shared -fPIC -static-libgcc -static-libstdc++" }.
