# Research: sources/linux/arch/parisc/include/asm/psw.h

## Purpose
Architecture header that defines PARISC processor status word bit definitions and PSW helper structures.

## Important APIs/Data Structures
Named structures: `struct pa_psw`. Important macros/constants: `PSW_I`, `PSW_D`, `PSW_P`, `PSW_Q`, `PSW_R`, `PSW_F`, `PSW_G`, `PSW_O`, `PSW_SM_I`, `PSW_SM_D`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `CONFIG_64BIT`, `__ASSEMBLER__`.

## Dependencies
Behavior/layout depends on config guards such as `CONFIG_64BIT`, `__ASSEMBLER__`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Structure and typedef definitions are ABI- or layout-sensitive for any assembly, firmware, or userspace-facing code that consumes them. Configuration splits under `CONFIG_64BIT`, `__ASSEMBLER__` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
