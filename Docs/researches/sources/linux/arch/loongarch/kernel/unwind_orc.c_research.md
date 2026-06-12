# Research: sources/linux/arch/loongarch/kernel/unwind_orc.c

## Purpose
This file implements the LoongArch ORC unwinder, using objtool-generated unwind metadata to reconstruct caller state precisely across normal code, exception vectors, modules, and ftrace trampolines. It is the high-fidelity unwinder for the architecture.

## Important APIs/Data Structures
Key entry points are `unwind_init()`, `unwind_module_init()`, `unwind_start()`, `unwind_next_frame()`, and `unwind_get_return_address()`. Core data structures are `struct orc_entry`, the `.orc_unwind` and `.orc_unwind_ip` tables, `orc_lookup[]` block index tables, and `struct unwind_state`/`struct stack_info`.

## Control Flow
Lookup begins in `orc_find()`, which chooses between fast vmlinux lookup, init-text lookup, module tables, and ftrace trampoline remapping. `unwind_next_frame()` fetches the ORC entry for `state->pc`, derives the next SP/FP/RA source from ORC register encodings, handles special `ORC_TYPE_REGS` interrupt/exception frames, normalizes PCs with `bt_address()`, and stops on `ORC_TYPE_END_OF_STACK` or any consistency error. Module tables are sorted at load time so binary search remains valid.

## Dependencies
The file depends on objtool-generated ORC sections, `asm/orc_*` definitions, `asm/exception.h` exception vector metadata, stack walking helpers, module support, and dynamic ftrace support when enabled. It also uses RCU to keep module ORC data stable while unwinding.

## Integration Points
The linker script must emit `ORC_UNWIND_TABLE`, modules call `unwind_module_init()` during load, and stack trace consumers use the common unwind API exported here. `bt_address()` also integrates architecture exception-vector PCs back to their logical handler symbols so traces remain readable.

## Risks
Corrupt or unsorted ORC tables disable the unwinder early. The code deliberately falls back to a fake frame-pointer entry for generated code such as BPF, but marks the state unreliable, so mixed ORC/non-ORC traces can degrade. Bugs in exception-vector translation or module trampoline remapping would produce convincing but wrong backtraces.

## Test/Build Signals
Build-time signals are the presence of valid `.orc_unwind*` sections and linker support for the lookup table. Runtime warnings such as "Bad or missing .orc_unwind table" or "Corrupt .orc_unwind table" are explicit failure signals, and correct unwinding of modules/ftrace/interrupt stacks is the behavioral validation target.
