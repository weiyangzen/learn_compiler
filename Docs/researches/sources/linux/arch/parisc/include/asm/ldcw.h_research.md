# Research: sources/linux/arch/parisc/include/asm/ldcw.h

## Purpose
Architecture header that defines PARISC load-and-clear-word alignment and inline atomic-lock instructions.

## Important APIs/Data Structures
The file is intentionally thin and mostly acts as a forwarding shim or manifest rather than owning a large API surface.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `CONFIG_PA20`, `CONFIG_SMP`.

## Dependencies
Behavior/layout depends on config guards such as `CONFIG_PA20`, `CONFIG_SMP`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior. Configuration splits under `CONFIG_PA20`, `CONFIG_SMP` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
