# Research: sources/llvm-project/compiler-rt/lib/orc/coff_platform.per_jd.cpp

## Purpose

`coff_platform.per_jd.cpp` supplies per-JITDylib COFF helper entry points. It anchors per-JD runtime support and forwards standard `atexit`-style calls with the object image base as the JITDylib handle.

## Important APIs and Data Structures

The exported marker is `__orc_rt_coff_per_jd_marker`. The per-JD forwarding APIs are `__orc_rt_coff_onexit_per_jd` and `__orc_rt_coff_atexit_per_jd`; they call the shared `__orc_rt_coff_onexit` and `__orc_rt_coff_atexit` implementations. The file also references the COFF linker-provided `__ImageBase` symbol.

## Control Flow

JITed per-JITDylib code calls the per-JD atexit wrappers without passing a header. The wrappers use `&__ImageBase` as the header argument, binding callbacks to the current JITDylib image. The shared COFF platform state later runs those callbacks during `dlclose`/deinitialization.

## Dependencies

The file depends on `compiler.h` for export attributes, COFF image-base linkage, and the shared COFF atexit functions declared in the implementation boundary.

## Integration Points

This file is meant to be linked into per-JITDylib COFF runtime support so code compiled with CRT atexit hooks can register cleanup against its own JITDylib rather than a process-global handle.

## Risks

Correct behavior depends on `__ImageBase` being available and representing the current JITDylib image. If the per-JD object is linked in an unexpected context, callbacks could be registered against the wrong handle. The marker has no behavior but may be used as a linkage/discovery anchor.

## Test and Build Signals

Build signals include successful COFF linkage with `__ImageBase` and exported per-JD symbols. Runtime signals include `atexit` and `_onexit` callbacks being associated with the right JITDylib and running when that JITDylib is closed.
