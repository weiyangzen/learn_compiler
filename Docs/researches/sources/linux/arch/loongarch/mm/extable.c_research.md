# Research: sources/linux/arch/loongarch/mm/extable.c

## Purpose
This file implements LoongArch exception-table fixup handling. It lets selected kernel faults recover by redirecting execution and optionally writing error/zero values into saved registers.

## Important APIs/data structures
- `fixup_exception(struct pt_regs *regs)`: main entry point from exception handling.
- `get_ex_fixup()`: computes absolute fixup target from relative exception-table encoding.
- `regs_set_gpr()`: writes a saved general-purpose register in `struct pt_regs` by byte offset.
- `ex_handler_fixup()`: generic branch-to-fixup handler.
- `ex_handler_uaccess_err_zero()`: stores `-EFAULT` and zero into designated registers, then redirects execution.
- `struct exception_table_entry`: carries `type`, `fixup`, and `data` fields.

## Control flow
- `fixup_exception()` looks up the current faulting PC with `search_exception_tables(exception_era(regs))`.
- If no entry is found, it returns `false` and the normal fault path continues.
- If an entry is found, it dispatches by `ex->type`:
  - `EX_TYPE_FIXUP`: just rewrites `regs->csr_era`.
  - `EX_TYPE_UACCESS_ERR_ZERO`: decodes encoded destination registers from `ex->data`, writes `-EFAULT` and `0`, and rewrites `csr_era`.
  - `EX_TYPE_BPF`: delegates to `ex_handler_bpf()` from the LoongArch BPF JIT.
- Any unknown type triggers `BUG()`.

## Dependencies
- Generic exception-table search from `linux/extable.h`.
- Uaccess and fixup encodings from `asm/asm-extable.h`.
- Register frame layout in `struct pt_regs`.
- BPF JIT integration through `ex_handler_bpf()`.

## Integration points
- Called from kernel fault handling in `mm/fault.c`.
- Supports safe recovery for copy-to/from-user sequences and JIT-generated BPF fault fixups.
- Relies on assembly-side exception table annotations to encode fixup metadata.

## Risks
- `regs_set_gpr()` trusts offset bounds but still performs raw pointer arithmetic on `pt_regs`; bad encodings could corrupt saved state.
- A missing exception-table annotation turns a recoverable fault into a fatal one.
- `BUG()` on unknown types makes type mismatches fail hard.

## Test/build signals
- Build signal: successful linkage against `ex_handler_bpf()` when BPF JIT support is present.
- Runtime signals: uaccess helpers should return `-EFAULT` instead of panicking on annotated faults, and BPF fault recovery should resume at generated fixups.
