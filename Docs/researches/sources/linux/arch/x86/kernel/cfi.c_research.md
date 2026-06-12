# Research: sources/linux/arch/x86/kernel/cfi.c

## Purpose
This file implements x86-side handling for compiler-generated Control Flow Integrity failures. It decodes trap-site instruction sequences for KCFI or FineIBT, reconstructs the expected type and attempted indirect-call target, and forwards that information to generic CFI failure reporting.

## Important APIs/Data Structures
- `decode_cfi_insn()`: decodes the compiler-emitted `movl/addl/je/ud2` sequence around a KCFI trap to recover the type ID and target register value.
- `handle_cfi_failure(struct pt_regs *regs)`: main trap handler returning `enum bug_trap_type`.
- `__ADDRESSABLE(__memcpy)`: forces emission of KCFI type metadata for functions that may otherwise lose indirect-call visibility in some configs.

## Control Flow
`handle_cfi_failure()` inspects the global `cfi_mode`. In `CFI_KCFI` mode it first checks `is_cfi_trap(addr)`, then uses `decode_cfi_insn()` to inspect bytes immediately preceding the `ud2` fault. In `CFI_FINEIBT` mode it delegates decoding to `decode_fineibt_insn()`. If decoding succeeds, the function calls `report_cfi_failure()` with the trap IP, decoded target, and expected type. If decoding fails in KCFI mode, it falls back to `report_cfi_failure_noaddr()`. If the trap is unrelated, it returns `BUG_TRAP_TYPE_NONE`.

## Dependencies
- Generic CFI support from `<linux/cfi.h>`.
- x86 instruction decoder and register-evaluation helpers from `<asm/insn.h>` and `<asm/insn-eval.h>`.
- Kernel fault-safe memory copy helper `copy_from_kernel_nofault()`.

## Integration Points
- Intended to be called from the x86 invalid-op / bug trap path when a `ud2` may represent a CFI trap.
- Bridges compiler-specific trap encoding to generic kernel CFI reporting.

## Risks
- The decoder assumes a specific instruction pattern produced by the compiler; compiler changes could invalidate the logic.
- Reading kernel text and interpreting register-based operands in trap context is low-level and sensitive to decode errors.
- Failure to decode does not break execution further, but it reduces observability by losing the true target/type context.

## Test/Build Signals
- Build signal is successful compilation with whichever CFI mode is configured.
- Runtime validation comes from meaningful diagnostics during deliberate or accidental indirect-call CFI violations.
