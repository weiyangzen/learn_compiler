# Research: sources/gcc/libgrust/libproc_macro_internal/Makefile.am

## Purpose
Automake recipe for building the C++ proc-macro support library as a static archive from the bridge implementation objects.

## Important APIs/Data Structures
Defines `TARGETLIB`, `REQUIRED_OFILES`, extensive propagated make flags, and an `all` target that archives the object files into `libproc_macro_internal.a`.

## Control Flow
The build flow propagates top-level GCC variables into the submake, compiles the listed `.cc` sources into objects, removes any stale archive, and recreates the library with `ar`.

## Dependencies
Depends on Automake, a C++ toolchain, GCC top-level variables, and the local bridge source files.

## Integration Points
Integrates the proc-macro runtime into GCC’s build by producing the static C++ archive consumed by the Rust bridge crate or surrounding link steps.

## Risks
The hand-maintained object list must stay synchronized with the source set; missing or extra objects create link failures that are only caught late.

## Test/Build Signals
Build signals are strong because the archive target explicitly enumerates every required object; no tests are defined.
