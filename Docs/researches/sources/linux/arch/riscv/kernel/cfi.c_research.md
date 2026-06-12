# Research: sources/linux/arch/riscv/kernel/cfi.c

## Purpose
Handles Clang Control Flow Integrity traps on RISC-V by decoding the compiler-generated trap sequence around an `ebreak` and reporting the failing target/type.

## Important APIs/Data Structures
- `decode_cfi_insn(struct pt_regs *regs, unsigned long *target, u32 *type)`.
- `handle_cfi_failure(struct pt_regs *regs)` returns `enum bug_trap_type`.
- Depends on register extraction and instruction classification helpers from `asm/insn.h`.

## Control Flow
When trap handling suspects a CFI event, `handle_cfi_failure()` first checks `is_cfi_trap(regs->epc)`. If true, it reads instructions around `epc`, validates that the pattern matches the compiler’s `beq` plus `jalr/c.jalr` sequence, extracts the expected type from the register used by the compare, extracts the actual indirect target from the branch destination register, and passes both to the generic CFI reporting helpers. If decoding fails, it falls back to address-only reporting.

## Dependencies
Uses generic Linux CFI reporting and RISC-V instruction decode helpers plus fault-safe kernel instruction loads.

## Integration Points
Called from the architecture trap path so CFI failures get surfaced as structured kernel bug reports instead of generic break exceptions.

## Risks
- Assumes the compiler emits the documented instruction sequence; compiler or ISA encoding changes could make decoding stale.
- Fault-safe reads around `epc` must succeed, or detail is lost and reporting degrades.

## Test/Build Signals
- Enabled only when the kernel is built with CFI support.
- Runtime signal is whether CFI traps resolve to `report_cfi_failure()` versus the less specific no-address path.
