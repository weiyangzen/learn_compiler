# Research: sources/linux/arch/arm64/include/asm/extable.h

## Purpose
Defines the arm64 exception-table entry layout and the helper interfaces for fault fixups and BPF-specific exception handling.

## Important APIs/Data Structures
- Structs: `exception_table_entry`, `pt_regs`.
- Functions and entry points: `ex_handler_bpf`, `insn_may_access_user`, `fixup_exception`.
- Important macros/constants: `__ASM_EXTABLE_H`, `ARCH_HAS_RELATIVE_EXTABLE`, `swap_ex_entry_fixup`.

## Control Flow
The runtime model is explicit in the comment: faulting instructions map to out-of-line fixup continuations. The header also provides the swap helper used when sorting relative exception tables.

## Dependencies
- Direct header dependencies are minimal; most value is in local constants or declarations.
- Configuration gates visible in this file: `CONFIG_BPF_JIT`.

## Integration Points
Supports uaccess fixups, fault-tolerant probing, BPF JIT exception handling, and general fault recovery on recoverable instructions.

## Risks
Corrupt extable metadata does not always crash immediately; it can redirect recovery to the wrong PC or lose the chance to recover from expected faults.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_BPF_JIT`, so meaningful coverage depends on building the relevant arm64 configurations.
