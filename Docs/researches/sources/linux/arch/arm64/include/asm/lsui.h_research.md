# Research: sources/linux/arch/arm64/include/asm/lsui.h

## Purpose
Adds the equivalent runtime-dispatch helper for the arm64 LSUI extension, selecting LSUI-specific atomic-style helpers when configured and supported.

## Important APIs/Data Structures
Important interfaces are `__LSUI_PREAMBLE` and `__lsui_llsc_body(op, ...)`.

## Control Flow
If `CONFIG_ARM64_LSUI` is enabled, `__lsui_llsc_body()` chooses between `__lsui_*` and `__llsc_*` implementations depending on the `ARM64_HAS_LSUI` CPU capability; otherwise it always falls back to the LL/SC backend.

## Dependencies
Depends on alternatives support, CPU capabilities, and whichever LL/SC and LSUI helper families the includer expects to exist.

## Integration Points
Used by arm64 low-level synchronization code that can benefit from LSUI instructions but must remain portable across CPUs lacking the extension.

## Risks
As with LSE, backend parity matters. Feature-detection or implementation mismatches can produce architecture-specific synchronization bugs that are difficult to reproduce.

## Test/Build Signals
Signals are successful `CONFIG_ARM64_LSUI` builds and correct runtime dispatch on CPUs with and without LSUI support.
