# Research: sources/linux/arch/alpha/include/asm/bug.h

## Purpose
This header defines the Alpha-specific `BUG()` trap used for fatal kernel assertions, routing them through PAL bug-check support when `CONFIG_BUG` is enabled.

## Important APIs/data structures
- `BUG()`: inline assembly issuing `call_pal PAL_bugchk` and embedding the source line and file pointer into the trap stream.
- `HAVE_ARCH_BUG`: advertises an architecture override to generic bug handling.
- Includes `asm-generic/bug.h` for the rest of the interface.

## Control flow
When `BUG()` executes, it enters PAL bug-check handling and then marks the path unreachable. The macro is conditionally available only under `CONFIG_BUG`; otherwise generic behavior applies.

## Dependencies
- `linux/linkage.h`.
- `asm/pal.h` for `PAL_bugchk`.
- Generic bug infrastructure.

## Integration points
- Used by Alpha kernel code needing hard-fail assertions.
- Also indirectly referenced by headers such as `err_ev7.h` through `BUG_ON()`.

## Risks
- The embedded file/line mechanism depends on module/global-pointer caveats noted in the comment; the implementation intentionally avoids `.gprel32`.
- Triggering `BUG()` is fatal by design, so misuse becomes a system kill switch.

## Test/build signals
- Build-time signal is successful macro expansion in Alpha compilation units.
- Runtime signal is meaningful bug-check behavior and postmortem metadata when assertions fire.
