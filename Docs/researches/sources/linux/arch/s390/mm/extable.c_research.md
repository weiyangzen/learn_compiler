# Research: sources/linux/arch/s390/mm/extable.c

## Purpose
Provides s390 exception-table lookup and fixup handlers for faulting instructions, especially unsafe access helpers, BPF probes, FPU control operations, and `mvcos` user-copy cases.

## Important APIs/Data Structures
- `s390_search_extables()`: searches the generic exception tables first, then the amode31 exception table.
- `struct exception_table_entry`: carries `type`, fixup target, and encoded handler metadata in `data`.
- Handler helpers: `ex_handler_fixup`, `ex_handler_ua_fault`, `ex_handler_ua_load_reg`, `ex_handler_zeropad`, `ex_handler_fpc`, `ex_handler_ua_mvcos`.
- `struct insn_ssf`: decodes the retry target instruction fields for `mvcos` length adjustment.
- `fixup_exception()`: central dispatch from trap handling.

## Control Flow
On a fault, `fixup_exception()` looks up the current instruction pointer in the exception tables. If an entry exists, it switches on `ex->type` and mutates `pt_regs`: set return registers to `-EFAULT`, zero partial outputs, reset FPC state, or redirect `psw.addr` to the fixup location. `mvcos` handlers additionally recompute the remaining transfer length so the retried instruction completes without crossing a bad page boundary.

## Dependencies
- Generic extable infrastructure from `linux/extable.h`.
- s390 metadata encodings from `asm/asm-extable.h` and `asm/extable.h`.
- `fpu_sfpc(0)` from `asm/fpu.h`.
- `ex_handler_bpf()` is defined in the s390 BPF JIT source and plugged in here through the shared exception type enum.

## Integration Points
- Called from s390 page-fault/trap paths when kernel accesses fault.
- Supports uaccess-style helpers, zero-padding loads, and BPF exception semantics.
- Extends generic Linux extable behavior with an extra amode31 table search.

## Risks
- The handler logic assumes the `data` bitfields match the assembler-side extable encodings exactly.
- `ex_handler_zeropad()` dereferences a real kernel address after rounding down; misuse outside carefully fenced fault sites would be unsafe.
- `mvcos` retry logic is tightly coupled to instruction encoding and page-boundary semantics.

## Test/Build Signals
- No standalone tests in this file; validation is indirect through trap recovery behavior.
- Strong build-time signal comes from the shared exception-type/bitfield definitions staying in sync across C and assembly/JIT code.
- Failure mode is explicit: unexpected entry types panic the kernel.
