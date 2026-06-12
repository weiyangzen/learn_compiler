# Research: sources/gcc/zlib/contrib/ada/readme.txt

## Purpose
This readme documents the Ada thick binding for zlib (`ZLib.Ada`), highlighting release changes, supported build flows, and example entry points for consumers.

## Important APIs/Data Structures
- Mentions Ada packages `ZLib` and `ZLib.Streams`.
- Calls out routines `ZLib.Read` and `Is_Open`.
- Notes exceptions and types such as `Status_Error`, `ULong`, and `Ada.Streams.Stream_Element`.
- Build entry points: `gnatmake test`, `gnatmake -Pzlib.gpr`, and ObjectAda project integration.

## Control Flow
The document first summarizes behavior changes from release 1.2 to 1.3, especially initialization requirements for `Read_Last` and new read/flush parameters. It then gives separate build procedures for GNAT and ObjectAda, and finishes with usage guidance that points readers to sample programs like `test.adb` and `read.adb`.

## Dependencies
- Requires a prebuilt zlib C library (`libz.a` or renamed `z.lib`).
- Depends on Ada toolchains: GNAT or Aonix ObjectAda.
- References project metadata like `zlib.gpr`.

## Integration Points
- Bridges Ada stream abstractions to zlib's C compression library.
- Integrates with Ada build systems via direct compiler invocation or project files.
- Uses example programs as acceptance tests and onboarding material.

## Risks
- The readme describes API-level incompatibility around `Read_Last` initialization, so older callers may break silently.
- 64-bit compatibility was historically problematic (`ULong` fix), which is a signal to audit representation assumptions in the binding sources.
- Build steps are compiler-specific and partially dated, so current toolchain drift is a likely maintenance risk.

## Test/Build Signals
- Successful `gnatmake` of `test` or the `zlib.gpr` project is the documented build signal.
- Example programs `test.adb` and `read.adb` are the intended smoke tests.
- The explicit assertion that `Stream_Element` is 8 bits acts as a compile/runtime safety check.
