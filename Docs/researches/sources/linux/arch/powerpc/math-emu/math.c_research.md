# Research: sources/linux/arch/powerpc/math-emu/math.c

## Purpose
Implements the classic PowerPC floating-point emulation dispatcher for non-SPE instructions. It decodes the trapped opcode, selects the matching helper function, marshals operands from thread FPR state or effective addresses, records FPSCR exceptions, and advances the trapped PC.

## Important APIs/Data Structures
The public entry point is `do_mathemu(struct pt_regs *regs)`. The other important internal API is `record_exception()`, which translates helper return flags into FPSCR state and decides whether an enabled exception should trap. Operand layout classes such as `AB`, `ABC`, `D`, `XE`, `XCR`, and `XFLB` drive how arguments are passed to the leaf helpers.

## Control Flow
`do_mathemu()` fetches the faulting instruction with `get_user`, decodes the primary and secondary opcode fields, assigns a function pointer and operand layout, materializes operand pointers from `current->thread.TS_FPR(...)` or effective addresses, flushes live FP state into the thread struct, calls the helper, optionally mirrors FPSCR result bits into CR1 when Rc is set, records exceptions, updates base registers for update-form loads, and finally increments NIP by 4.

## Dependencies
Depends on `pt_regs`, `current->thread` FP storage, `asm/sfp-machine.h`, `math-emu/double.h`, uaccess helpers, and the many per-instruction leaf implementations built by the directory Makefile.

## Integration Points
This file is the hub that connects the trap path to leaf emulators such as `fadd`, `lfs`, `mtfsf`, and `fcmpo`. Build configuration can replace some helpers with inline no-op stubs when hardware handles those instructions directly.

## Risks
Decoder/operand-layout drift is the main risk because correctness depends on matching an opcode to the right helper signature and source register fields. Several helpers return `0` instead of propagating `FP_CUR_EXCEPTIONS`, so behavior can be limited by the leaf implementation quality as much as by the dispatcher itself.

## Test/Build Signals
Build signals come from `math-emu/Makefile`, which always builds this dispatcher when emulation is enabled. No dedicated self-test is present in the listed subset.
