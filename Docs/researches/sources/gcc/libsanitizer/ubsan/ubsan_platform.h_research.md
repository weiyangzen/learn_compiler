# Research: sources/gcc/libsanitizer/ubsan/ubsan_platform.h

## Purpose
Defines the supported-platform gate for UBSan and centralizes the `CAN_SANITIZE_UB` feature macro.

## Important APIs/Data Structures
- Key macros/constants: `UBSAN_PLATFORM_H`, `CAN_SANITIZE_UB`.

## Control Flow
The header resolves `CAN_SANITIZE_UB` only if it has not already been forced by the build. All other UBSan translation units use that macro to compile out unsupported code paths cleanly.

## Dependencies
Important compile/runtime gates: `UBSAN_PLATFORM_H`, `CAN_SANITIZE_UB`.

## Integration Points
It is the first include in most UBSan source files and therefore the coarse feature switch for the whole runtime subtree.

## Risks
Platform gating bugs either disable UBSan on supported targets or allow unsupported configurations to build until later failures. Because so many files branch on this macro, mistakes here have wide impact.

## Test/Build Signals
The direct signal is whether unsupported targets stop at clear compile-time gates and supported targets build the full runtime.
