# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContext_powerpc.h

## Purpose
This header enumerates PowerPC DWARF/EHFrame register numbers used by LLDB register metadata and unwind logic. It covers scalar GPR/FPR registers, key control registers, program counter, and Altivec vector registers.

## Important APIs/data structures
The only data structure is an enum starting at `dwarf_r0_powerpc`. It assigns register numbers for r0-r31, f0-f31, condition/floating/status registers, XER/LR/CTR/PC, VRSAVE, and vector registers v0-v31. Some values are sparse to match the ABI, such as XER at 101, LR at 108, and vector registers at 1124.

## Control flow
There is no executable control flow. Consumers import constants for `RegisterInfo::kinds` fields.

## Dependencies
The file has no includes beyond its include guard. It is intentionally a small architecture numbering header.

## Integration points
PowerPC register-info providers use these constants to align LLDB register metadata with DWARF unwind information and expression register references.

## Risks
Sparse numbering is easy to damage if new entries are inserted without explicit values. Incorrect LR, CTR, PC, or vector register numbering would affect unwinding, expression evaluation, and vector register presentation.

## Test/build signals
Build failures surface missing constants in PowerPC register tables. Behavioral tests should cover frame unwinding through LR/PC and DWARF expression access to GPR, FPR, and vector registers.
