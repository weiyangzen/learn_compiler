# Research: sources/linux/arch/x86/math-emu/fpu_arith.c

## Purpose
Implements the register-to-register arithmetic instruction wrappers for the emulator's x87 stack machine.

## Important APIs/Data Structures
Exports instruction handlers such as `fadd__()`, `fmul__()`, `fsub__()`, `fsubr_()`, `fdiv__()`, `fdivr_()`, their `st(i),st` variants like `fadd_i()` and `fdiv_i()`, and pop variants like `faddp_()` and `fdivp_()`. The wrappers delegate real arithmetic to `FPU_add()`, `FPU_mul()`, `FPU_sub()`, and `FPU_div()`.

## Control Flow
Each handler clears condition-code bit `C1`, selects the correct operand orientation by combining flags such as `REV` and `DEST_RM`, calls the underlying arithmetic engine, and optionally pops the x87 stack if the opcode is a `...p` form and the operation completed successfully.

## Dependencies
Depends on emulator-global register access macros from `fpu_system.h`/`fpu_emu.h`, control-word state, and status-word helpers such as `clear_C1()`.

## Integration Points
The dispatch tables in `fpu_entry.c` call these handlers for register-register opcodes. This file is therefore a thin instruction-decoding layer between the opcode tables and the deeper arithmetic implementations in other source files.

## Risks
The wrapper logic is simple but semantically important: `REV`, destination selection, and whether to pop only on success must match x87 opcode definitions exactly. A one-bit flag error would invert subtraction/division semantics or corrupt the stack.

## Test/Build Signals
No tests are present. Build signals come from the prototype list in `fpu_proto.h` and the way `fpu_entry.c` hardwires these symbols into the instruction table.
