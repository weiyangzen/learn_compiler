# Research: sources/linux/arch/x86/include/asm/extable_fixup_types.h

## Purpose
Defines the bit layout and semantic tags stored in x86 exception-table fixup metadata, letting fault handlers decode how a faulting instruction should be repaired.

## Important APIs/Data Structures
- Important macros/constants: `_ASM_X86_EXTABLE_FIXUP_TYPES_H`, `EX_DATA_TYPE_MASK`, `EX_DATA_REG_MASK`, `EX_DATA_FLAG_MASK`, `EX_DATA_IMM_MASK`, `EX_DATA_REG_SHIFT`, `EX_DATA_FLAG_SHIFT`, `EX_DATA_IMM_SHIFT`, `EX_DATA_REG`, `EX_DATA_FLAG`, `EX_DATA_IMM`, `EX_REG_DS` (plus 34 more in the file)

## Control Flow
No runtime functions live here. Control flow is indirect: producers combine type, register, flag, and immediate fields into one word; fault handlers later mask and shift those fields to decide how to resume execution.

## Dependencies
- No direct includes; consumers depend on the includer to supply surrounding type context where needed.
- Build signal from the file itself: approximately 71 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Consumed by exception-table assembly and C-side fixup handlers that interpret extable entries for uaccess, MSR access, FPU restore, copy-length correction, SGX, and FRED ERETU repair paths.

## Risks
The header is pure metadata, but every constant is ABI-like: changing type numbers, flag positions, or signed immediate packing would silently desynchronize the assembler, extable generators, and runtime fixup code.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
