# Research: sources/linux/arch/arm/include/asm/dcc.h

## Purpose
Defines ARM-specific constants, types, and helper interfaces for dcc.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `__dcc_getstatus`, `volatile`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is concentrated in inline helpers such as `__dcc_getstatus`, `volatile`; these paths emit low-level instructions like `mrc`, `mcr` directly at the call site.

## Dependencies
- Direct includes are `asm/barrier.h`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `__dcc_getstatus`, `volatile`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Inline assembly is a primary risk area because it assumes specific ARM instruction availability, register conventions, and toolchain behavior.

## Test/Build Signals
- This file does not expose a conventional self-named include guard, so safe inclusion depends more on include discipline and the surrounding build context.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
