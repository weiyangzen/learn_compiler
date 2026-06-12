# Research: sources/linux/arch/parisc/include/asm/sections.h

## Purpose
Architecture header that defines PARISC section symbol exports and optional function-descriptor typing.

## Important APIs/Data Structures
Typedefs/aliases: `func_desc_t`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `CONFIG_HAVE_FUNCTION_DESCRIPTORS`.

## Dependencies
Direct include dependencies: `asm/elf.h`, `asm-generic/sections.h`. Behavior/layout depends on config guards such as `CONFIG_HAVE_FUNCTION_DESCRIPTORS`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior. Configuration splits under `CONFIG_HAVE_FUNCTION_DESCRIPTORS` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
