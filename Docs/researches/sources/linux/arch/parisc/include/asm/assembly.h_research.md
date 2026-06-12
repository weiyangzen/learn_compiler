# Research: sources/linux/arch/parisc/include/asm/assembly.h

## Purpose
Architecture header that defines PARISC architecture-specific constants, declarations, inline helpers, and ABI-visible layouts.

## Important APIs/Data Structures
Important macros/constants: `RP_OFFSET`, `FRAME_SIZE`, `CALLEE_REG_FRAME_SIZE`, `REG_SZ`, `ASM_ULONG_INSN`, `FRAME_ALIGN`, `CALLEE_FLOAT_FRAME_SIZE`, `CALLEE_SAVE_FRAME_SIZE`, `LDCW`, `BL`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `CONFIG_64BIT`, `CONFIG_PA20`, `__ASSEMBLER__`.

## Dependencies
Direct include dependencies: `asm/asm-offsets.h`, `asm/page.h`, `asm/types.h`, `asm/asmregs.h`, `asm/psw.h`. Behavior/layout depends on config guards such as `CONFIG_64BIT`, `CONFIG_PA20`, `__ASSEMBLER__`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior. Configuration splits under `CONFIG_64BIT`, `CONFIG_PA20`, `__ASSEMBLER__` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
