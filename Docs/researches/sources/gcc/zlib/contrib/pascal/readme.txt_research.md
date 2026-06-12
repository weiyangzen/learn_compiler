# Research: sources/gcc/zlib/contrib/pascal/readme.txt

## Purpose
Documents the Pascal/Delphi/Kylix binding layer for zlib, explaining what files exist in the directory, how the Pascal type mapping works, which zlib features are intentionally omitted, and the licensing terms for the Pascal interface and example code.

## Important APIs/data structures
- The file references `zlibpas.pas` as the actual Pascal interface unit.
- It references `example.pas` as the usage example and `zlibd32.mak` as the Borland C++ build file.
- Important design decision: C types like `int`, `uInt`, `long`, and `uLong` are mapped directly to similarly sized Pascal types rather than custom unsigned aliases.
- Explicit omission: `gz*` functions are not translated into Pascal due to C runtime and varargs interoperability issues.

## Control flow
- This is documentation, not executable code. Its content is organized as directory inventory, compatibility notes, and legal notes.
- The compatibility section explains the binding strategy first, then calls out naming conflicts with Borland's own `ZLib` unit, then details calling-convention assumptions, and finally explains why `gz*` APIs were excluded.

## Dependencies
- Depends conceptually on the presence of `zlibpas.pas`, `example.pas`, and `zlibd32.mak` in the same contrib directory.
- Assumes Pascal compilers that support `cdecl`; it explicitly states old Turbo Pascal does not work with this interface.
- Relies on the upstream zlib C ABI and type widths remaining compatible with the Pascal declarations.

## Integration points
- Serves as the onboarding documentation for Pascal consumers of zlib in this contrib area.
- Bridges zlib's C API into Delphi/Kylix ecosystems while deliberately leaving out `gz*` wrappers.
- The legal section ties the binding and example program back to zlib-style licensing, supporting redistribution with the rest of zlib.

## Risks
- The documented direct type mapping avoids namespace pollution but can hide signed/unsigned mismatches for Pascal users expecting exact C semantics.
- The omission of `gz*` functions means Pascal users do not get the full zlib surface through this binding.
- Calling-convention assumptions are compiler-sensitive; mismatches would break binary interoperability even if the declarations compile.

## Test/build signals
- The only build signal in this file is `zlibd32.mak`, which indicates Borland C++ was an intended toolchain for the Pascal interface.
- The presence of `example.pas` is the main usage-validation signal, but it is outside the assigned file list.
- This readme is a maintenance signal rather than an executable test artifact.
