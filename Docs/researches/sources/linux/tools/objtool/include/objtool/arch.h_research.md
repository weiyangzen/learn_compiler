# Research: sources/linux/tools/objtool/include/objtool/arch.h

## Purpose

`arch.h` defines the generic architecture interface between objtool core code and per-architecture implementations. It also defines architecture-neutral instruction types and stack-operation descriptors used by validation.

## Important APIs and Data Structures

- `enum insn_type` describes control-flow and semantic classes such as calls, jumps, returns, syscalls, BUGs, traps, ENDBR, and other instructions.
- `enum op_dest_type`, `enum op_src_type`, `struct op_dest`, `struct op_src`, and `struct stack_op` model stack-relevant instruction effects.
- Required/optional arch hooks include instruction decoding, initial CFI state, ftrace matching, callee-saved register tests, jump destination math, relocation addend adjustment, NOP/RET bytes, unwind hint decoding, retpoline/rethunk classification, relocation classification, relocation size, jump-table symbol offset, and disassembly initialization.

## Control Flow

The header has no implementation flow. It defines the calls that `check.c`, `elf.c`, `disas.c`, and ORC code make into the selected architecture implementation.

## Dependencies

It depends on generic objtool file definitions, CFI definitions, Linux list helpers, boolean types, and optionally BFD disassembly headers under `DISAS`.

## Integration Points

Architecture `decode.c`, `special.c`, and `orc.c` files implement these hooks. `check.c` consumes `enum insn_type` and `struct stack_op` while building and validating control-flow state. `elf.c` and metadata writers use relocation hooks. `disas.c` uses the disassembly hook.

## Risks

The generic checker assumes architecture hooks follow precise contracts: instruction length must advance, stack ops must describe CFI-relevant effects, jump destinations must use section offsets, and relocation addends must match target ABI rules. Adding an instruction type or stack op requires updates across decoders, validation, and diagnostics.

## Test and Build Signals

Signals include all architecture implementations compiling against the interface, no missing hook definitions for enabled features, correct validation behavior across supported architectures, and disassembly builds succeeding only when the `DISAS` path is enabled.
