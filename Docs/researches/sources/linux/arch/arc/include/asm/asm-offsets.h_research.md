# Research: sources/linux/arch/arc/include/asm/asm-offsets.h

## Purpose
Provides the ARC wrapper that exposes generated assembly offsets to C and assembly users through a stable architecture-local include path.

## Important APIs/Data Structures
- Included headers `generated/asm-offsets.h`: upstream contracts this header extends or wraps.

## Control Flow
There is no logic beyond the single include of `<generated/asm-offsets.h>`. The control point is build-time generation of that file elsewhere in the kernel build.

## Dependencies
- Header dependencies: `generated/asm-offsets.h`.

## Integration Points
Any ARC assembly or low-level header that needs generated structure offsets includes this wrapper rather than depending on the generated path directly.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Many declarations here represent hardware contracts; stale constants or layout assumptions can desynchronize software from the underlying CPU implementation.

## Test/Build Signals
- The main build signal is successful inclusion of architecture headers such as `generated/asm-offsets.h`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
