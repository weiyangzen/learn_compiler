# Research: sources/linux/arch/powerpc/platforms/ps3/hvcall.S

## Purpose
This assembly file generates the concrete PS3 LV1 hypercall wrapper functions. It turns the declarative hypercall list in `asm/lv1call.h` into `_lv1_*` functions that marshal arguments, invoke the hypervisor call instruction, sign-extend the return code, and store output values.

## Important APIs/Data Structures
- `lv1call` expands to the raw hypervisor opcode plus `extsw r3, r3` to normalize the status return.
- Macro families such as `LV1_0_IN_0_OUT`, `LV1_1_IN_3_OUT`, and `LV1_7_IN_6_OUT` implement different input/output arities.
- The final `#define LV1_CALL(...) ...` plus `#include <asm/lv1call.h>` instantiates all wrappers.

## Control Flow
Each generated wrapper follows the same pattern. It saves LR, allocates a minimal stack frame, preserves any output-pointer arguments on the stack if needed, loads the LV1 API number into `r11`, executes the hypervisor call, restores the stack frame, writes returned values from `r4`..`r10` back through the saved output pointers, restores LR, and returns.

The file uses many macro variants because the PowerPC calling convention and the LV1 ABI allow different numbers of input registers and output registers. For larger output signatures, the code fetches saved pointer arguments either from the temporary pre-frame spill area or from the standard parameter save area in the caller frame.

## Dependencies
- PowerPC assembly helpers and ABI offsets from `ppc_asm.h`, `processor.h`, and `ptrace.h`.
- The hypercall manifest in `asm/lv1call.h`, which is the single source of truth for API names and arities.

## Integration Points
- `exports.c` exports the generated `_lv1_*` symbols to modules.
- PS3 platform code uses these wrappers directly for device, memory, IRQ, HTAB, and notification operations.

## Risks
- The correctness of stack layout and saved output-pointer placement is entirely macro-driven; subtle calling-convention mistakes would corrupt memory silently.
- The file assumes the low-level hypervisor opcode and output-register ordering are stable.
- Because every wrapper is generated from the same include list, any bad entry in `lv1call.h` propagates broadly.

## Test/Build Signals
- Successful assembly and linkage with `exports.c` is the basic build signal.
- The use of one central hypercall list for both implementation and export is a strong indicator that code generation, not hand-written stubs, is the intended maintenance model.
