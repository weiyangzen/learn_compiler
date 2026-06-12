# Research: sources/linux/arch/x86/include/asm/frame.h

## Purpose
Provides assembly macros for creating, tearing down, or omitting conventional frame-pointer stack frames in x86 assembly, with objtool-friendly variants for encoded frame pointers.

## Important APIs/Data Structures
- Important macros/constants: `_ASM_X86_FRAME_H`, `FRAME_BEGIN`, `FRAME_END`, `ENCODE_FRAME_POINTER`, `ENCODE_FRAME_POINTER`, `FRAME_OFFSET`, `ENCODE_FRAME_POINTER`, `FRAME_BEGIN`, `FRAME_END`, `FRAME_OFFSET`

## Control Flow
Pure macro header: assembly functions expand `FRAME_BEGIN`, optional encoded frame-pointer setup, and `FRAME_END` according to configuration.

## Dependencies
- Direct includes: `<asm/asm.h>`.
- Build signal from the file itself: approximately 113 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Included by handwritten x86 assembly that must match the kernel’s frame-pointer, stack-unwinding, and objtool validation rules on 32-bit and 64-bit builds.

## Risks
Frame setup is part of unwindability and tooling correctness. A wrong macro expansion can break stack traces, ORC metadata expectations, or debugger visibility even if code still runs.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
