# Research: sources/linux/arch/parisc/math-emu/fpudispatch.c

## Purpose
Acts as the main PA-RISC floating-point emulation dispatcher. It decodes trapped instructions, selects the correct emulation helper, and updates architectural status bits for emulated floating-point operations.

## Important APIs/Data Structures
Top-level entry points: `fpudispatch()` for assist-exception driven decode and `emfpudispatch()` for emulating absent coprocessor instructions.
Major internal decoders: `decode_0c()`, `decode_0e()`, `decode_06()`, `decode_26()`, `decode_2e()`, plus `update_status_cbit()`.
Key data structures are the raw instruction word `ir`, the emulated register block `fpregs[]`, and the floating-point status word stored at `fpregs[0]`. Decode helpers use field-extraction macros such as `get_major`, `get_class`, `get_subop`, and architectural constants like `EM_FPU_TYPE_OFFSET`.

## Control Flow
`fpudispatch()` first synthesizes FPU-type flags from `boot_cpu_data`, then derives class/subop based on PA1.1 vs PA2.0 encoding rules, and dispatches by exception code to the appropriate major-op decoder. `emfpudispatch()` follows a similar path but keys off the instruction major opcode itself.
`decode_0c()` handles copies, sign transforms, square root, round-to-integer, comparisons, and many conversion operations. `decode_0e()`, `decode_06()`, `decode_26()`, and `decode_2e()` cover additional arithmetic, multiply/divide, and fused operations. The leaf calls pass pointers into `fpregs[]` to helpers such as `sgl_fsqrt`, `dbl_frnd`, `sgl_fcmp`, and the fused multiply-add routines, then `update_status_cbit()` merges condition-code results back into the architectural status word.

## Dependencies
Direct includes: `float.h`, `<linux/bug.h>`, `<linux/kernel.h>`, and `<asm/processor.h>`.
It depends heavily on the full math-emulation library for single, double, and conversion helpers, on status-bit macros from `float.h`, and on CPU-type information exported by the PARISC processor layer.

## Integration Points
This file is the hub between trap handling and arithmetic emulation. Trap code passes the faulting instruction and emulated register frame here; the dispatcher then invokes arithmetic helpers from the `math-emu` directory and writes results back into the shared `fpregs[]` register image.
It also exposes architectural behavior such as `COPR_INST` version reporting and PA2.0-only conversion gating, so it effectively defines the public execution contract for the software FPU.

## Risks
The file is large and table-free, so instruction coverage is encoded in nested switch statements and hand-written register-index calculations. Any decode mistake can mis-route an opcode to the wrong helper or produce invalid exception codes. The file also mixes kernel-facing concerns, CPU-generation feature checks, and floating-point semantics, which makes refactoring risky.

## Test/Build Signals
Build signal: successful linking against the full math-emulation helper set and no missing opcode-family symbols.
Behavioral signals: FP assist trap tests covering each major opcode family, PA1.1 vs PA2.0 decode differences, status-bit updates after compares, and `COPR,0,0` emulation version queries.
