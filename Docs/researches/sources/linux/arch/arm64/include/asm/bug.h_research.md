# Research: sources/linux/arch/arm64/include/asm/bug.h

## Purpose
Provides the arm64 definitions of `BUG()` and warning trap emission by routing them through architecture-specific breakpoint metadata.

## Important APIs/Data Structures
- Functions and entry points: `volatile`.
- Important macros/constants: `_ARCH_ARM64_ASM_BUG_H`, `__BUG_FLAGS`, `BUG`, `__WARN_FLAGS`, `HAVE_ARCH_BUG`.

## Control Flow
The main flow is macro expansion: `BUG()` emits `ASM_BUG_FLAGS`, marks the path unreachable, and relies on generic bug handling for the surrounding interface.

## Dependencies
- Direct header dependencies: `<linux/stringify.h>`, `<asm/asm-bug.h>`, `<asm-generic/bug.h>`.
- Delegates part of the contract to shared `asm-generic` infrastructure rather than reimplementing it locally.

## Integration Points
Ties `asm/asm-bug.h` to `asm-generic/bug.h`, giving generic kernel assertions an arm64 trap encoding.

## Risks
If flags or emitted instructions drift from the exception-decoding side, bug reports can lose source metadata or stop trapping reliably.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
