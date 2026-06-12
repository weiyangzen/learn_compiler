# Research: sources/linux/arch/parisc/include/asm/bug.h

## Purpose
Architecture header that defines PARISC bug-trap and warning encodings used by low-level assertions.

## Important APIs/Data Structures
Primary exported declarations: `unreachable`, `__WARN`, `unlikely`. Important macros/constants: `HAVE_ARCH_BUG`, `HAVE_ARCH_WARN_ON`, `PARISC_BUG_BREAK_ASM`, `PARISC_BUG_BREAK_INSN`, `BUG`, `WARN_ON`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `CONFIG_BUG`, `CONFIG_GENERIC_BUG_RELATIVE_POINTERS`, `CONFIG_DEBUG_BUGVERBOSE`.

## Dependencies
Direct include dependencies: `asm-generic/bug.h`. Behavior/layout depends on config guards such as `CONFIG_BUG`, `CONFIG_GENERIC_BUG_RELATIVE_POINTERS`, `CONFIG_DEBUG_BUGVERBOSE`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior. Configuration splits under `CONFIG_BUG`, `CONFIG_GENERIC_BUG_RELATIVE_POINTERS`, `CONFIG_DEBUG_BUGVERBOSE` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
