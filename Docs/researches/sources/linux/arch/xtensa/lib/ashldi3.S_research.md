# Research: sources/linux/arch/xtensa/lib/ashldi3.S

**Purpose**
Provides the software helper for 64-bit arithmetic left shift on Xtensa targets lacking a compiler-emitted inline sequence.

**Important APIs/Data Structures**
- Entry/export `__ashldi3`.
- Endianness-sensitive register aliases `uh`/`ul` mapping the high and low 32-bit halves.

**Control Flow**
The helper checks whether the shift count is below 32. For smaller shifts it uses Xtensa shift-source instructions to move bits from the low half into the high half, then shifts the low half in place. For shifts of 32 or more it moves the low half into the high half and zeroes the low half.

**Dependencies**
- Xtensa ABI entry/return macros and core ISA shift instructions.

**Integration Points**
- Linked from the Xtensa lib Makefile and typically used to satisfy compiler-generated references from 64-bit C arithmetic.

**Risks**
- Relies on the ABI/endian mapping of return registers; changing calling conventions or register aliases breaks results silently.
- Shift edge cases are encoded manually in assembly rather than shared with compiler runtime libraries.

**Test/Build Signals**
- Build signal: exported symbol from the Xtensa support library.
- Runtime signal: correctness is inferred from any kernel code that emits 64-bit shift helpers; there is no dedicated self-test here.
