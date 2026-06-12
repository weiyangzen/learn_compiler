# Research: sources/linux/arch/riscv/mm/extable.c

## Purpose
Implements RISC-V exception-table fixup handling for generic fault recovery, uaccess error reporting, and some alignment-related fixups.

## Important APIs/data structures
- `fixup_exception(struct pt_regs *regs)`.
- Helper handlers `ex_handler_fixup()`, `ex_handler_uaccess_err_zero()`, and `ex_handler_load_unaligned_zeropad()`.
- Exception metadata fields decoded from `struct exception_table_entry`.

## Control flow
- Lookup uses `search_exception_tables(regs->epc)`.
- Handler type selects either a plain PC redirect, BPF-specific handler, uaccess error+zero register fixup, or unaligned-load zero-padding emulation.
- Register access helpers translate encoded GPR indices into offsets within `struct pt_regs`.

## Dependencies
- Generic exception-table infrastructure, extable encoding macros, ptrace register layout, and external `ex_handler_bpf()`.

## Integration points
- Used by page-fault and trap paths to recover from anticipated kernel faults.
- Works directly with the `_asm_extable` annotations emitted by uaccess assembly.

## Risks
- The encoded register-offset scheme must stay synchronized with extable metadata producers.
- Unaligned zeropad logic dereferences kernel memory directly after masking the address, so it assumes the faulting context made that safe enough for emulation.

## Test/build signals
- Runtime signal is successful recovery from uaccess faults and other annotated fixups instead of kernel oops.
