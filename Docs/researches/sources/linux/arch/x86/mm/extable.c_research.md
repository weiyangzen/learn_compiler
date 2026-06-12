# Research: sources/linux/arch/x86/mm/extable.c

## Purpose
Implements x86 exception-table lookup and fixup dispatch, translating faulting instruction addresses into recovery handlers for uaccess, MSR access, FPU restore, SGX, FRED, and other fault-tolerant kernel sequences.

## Important APIs/Data Structures
- Helper `pt_regs_nr()` converts encoded register indices into `pt_regs` field pointers.
- `ex_fixup_addr()` computes the fixup target from an exception-table entry.
- Handler family includes `ex_handler_default()`, `ex_handler_zeropad()`, `ex_handler_fault()`, `ex_handler_sgx()`, `ex_handler_fprestore()`, `ex_handler_uaccess()`, `ex_handler_msr()`, `ex_handler_clear_fs()`, `ex_handler_imm_reg()`, `ex_handler_ucopy_len()`, and optional `ex_handler_eretu()`.
- Exports `ex_get_fixup_type()`, `fixup_exception()`, and `early_fixup_exception()`.

## Control Flow
- `fixup_exception()` searches the exception tables using the faulting `regs->ip`, decodes type/reg/immediate fields from `e->data`, and dispatches to the matching handler.
- Handlers either rewrite registers, set error codes, sanitize FPU state, emulate safe failure returns, or redirect instruction flow to the fixup address.
- `ex_handler_zeropad()` uniquely decodes the original instruction bytes to recover a short load across a page boundary.
- `early_fixup_exception()` is a restricted boot-time wrapper that still uses the normal fixup machinery once the early IDT is ready, otherwise prints diagnostics and halts.

## Dependencies
- Includes kernel exception-table, uaccess, scheduler debug, Xen, FPU API, FRED, SEV, traps, SGX, and instruction-decoder headers.
- Depends on `search_exception_tables()`, `insn_decode()`, `handle_bug()`, `fpu_reset_from_exception_fixup()`, and multiple architecture helpers/macros.

## Integration Points
- This is a central fault-recovery mechanism used throughout x86 kernel code via annotated exception-table entries.
- It interfaces with userspace access paths, MSR helpers, SGX ENCLS handling, FPU context restore, and early boot fault recovery.
- The page-fault and trap handlers consult this logic to decide whether a fault is recoverable.

## Risks
- Incorrect fixup dispatch can convert real bugs into silent corruption or crash legitimate recovery paths.
- Some handlers decode and partially emulate the original faulting instruction, which is inherently fragile.
- The code spans early boot, normal runtime, and optional FRED/Xen/SGX feature paths, so configuration coverage matters.

## Test/Build Signals
- No file-local tests.
- Runtime validation comes from broad kernel fault-recovery behavior, safe uaccess tests, MSR fault paths, and boot-time exception handling.
