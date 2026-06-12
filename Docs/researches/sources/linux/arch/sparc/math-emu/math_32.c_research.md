# Research: sources/linux/arch/sparc/math-emu/math_32.c

## Purpose
Emulates trapped SPARC32 floating-point instructions in software when the hardware FPU reports unfinished or unimplemented operations. It drains queued FP instructions, decodes operands from thread FP state, executes soft-fp operations, and updates the FSR and register file.

## Important APIs/Data Structures
- Entry points: `do_mathemu`, `do_one_mathemu`, `record_exception`.
- Consumes `struct pt_regs`, `struct task_struct`, `thread.fpqdepth`, `thread.fpqueue`, `thread.fsr`, and `thread.float_regs`.
- Defines opcode constants for scalar, double, quad, conversion, and compare instructions.
- Uses soft-fp macros such as `FP_ADD_*`, `FP_DIV_*`, `FP_CONV`, `FP_PACK_*`, `FP_UNPACK_*`, and `FP_SET_EXCEPTION`.

## Control Flow
- `do_mathemu` records a perf emulation event, then either fetches a precise trapped instruction from `regs->pc` or drains the deferred FPU queue from the owning thread state.
- After each emulated instruction, success advances PC state or clears queue status; failure leaves trap bits to drive signal handling.
- `do_one_mathemu` decodes FPOP1/FPOP2 opcodes into a compact `type` descriptor, validates register-number alignment rules for double and quad values, unpacks operands, runs the appropriate soft-fp operation, then packs results back into the emulated register file or FSR condition-code fields.
- `record_exception` translates soft-fp exception bits into FSR CEXC/AEXC/TEM behavior and decides whether the operation should trap or merely update sticky state.

## Dependencies
- Includes kernel scheduling, MM, perf, and uaccess headers plus local `sfp-util_32.h` and shared soft-fp headers.
- Depends heavily on macro contracts from `soft-fp.h`, `single.h`, `double.h`, and `quad.h`.

## Integration Points
- Tied directly to SPARC trap handling and thread FPU state management.
- Uses `perf_sw_event(PERF_COUNT_SW_EMULATION_FAULTS, ...)` for observability.
- Shares arithmetic helper conventions with `sfp-util_32.h` and mirrors behavior that hardware FSR semantics would normally provide.

## Risks
- The decoder is opcode-dense and hand-maintained; unsupported or misclassified opcodes silently turn into failed emulation.
- Register packing rules for quad and double values are architecture-specific and easy to violate.
- A file comment notes an unresolved queue reload/context-switch concern, which is a design risk rather than a local syntax issue.

## Test/Build Signals
- Built as the only math emulation object for 32-bit SPARC through `math-emu/Makefile`.
- Useful runtime signals are successful queue draining, correct PC advancement on precise traps, and correct SIGFPE behavior for trapping exceptions.
