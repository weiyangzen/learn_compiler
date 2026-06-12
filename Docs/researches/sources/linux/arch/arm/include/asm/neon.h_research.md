# Research: sources/linux/arch/arm/include/asm/neon.h

## Purpose
Only supported way of using NEON code in the kernel is by isolating it in a (1) Current GCC (4.7) might generate NEON instructions at O3 level if

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `kernel_neon_begin`, `kernel_neon_end`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `cpu_has_neon`, `kernel_neon_begin`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `kernel_neon_begin`, `kernel_neon_end` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `asm/hwcap.h`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `kernel_neon_begin`, `kernel_neon_end`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- This file does not expose a conventional self-named include guard, so safe inclusion depends more on include discipline and the surrounding build context.
- Compile-time or debug-oriented safety markers present here include `BUILD_BUG_ON`, `BUILD_BUG_ON_MSG`, `BUG`.
