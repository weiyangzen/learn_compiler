# Research: sources/linux/arch/x86/mm/pf_in.c

## Purpose
This file decodes a narrow set of x86 memory-access instructions for the mmiotrace fault-injection path. It classifies faulting instructions, computes memory widths, and extracts register or immediate operands from `pt_regs`.

## Important APIs/data structures
- `get_ins_type()` classifies an instruction as `REG_READ`, `REG_WRITE`, `IMM_WRITE`, or `OTHERS`.
- `get_ins_mem_width()` and the internal `get_ins_reg_width()` derive operand widths.
- `get_ins_reg_val()` reads the register operand value from `struct pt_regs`.
- `get_ins_imm_val()` extracts immediate payloads from matching store instructions.
- `struct prefix_bits` tracks operand-size, REX, and register-extension prefix state.
- Static opcode tables define the supported instruction subset for 32-bit and 64-bit builds.

## Control flow
- Each decoder starts by advancing through prefixes via `skip_prefix()` and then decoding one- or two-byte opcodes with `get_opcode()`.
- `get_ins_type()` compares the opcode against fixed lookup tables.
- Width helpers derive byte/word/dword/qword behavior from opcode plus prefix state.
- Register extraction decodes the ModRM register field, maps it to the right `pt_regs` slot, and returns the appropriately sized value.
- Immediate extraction walks past ModRM displacement bytes and reads the literal with the previously computed width.

## Dependencies
- Depends on `struct pt_regs` from `<linux/ptrace.h>`.
- Shares enum/API declarations with `pf_in.h`.
- Uses kernel logging for unsupported opcode/reg diagnostics.

## Integration points
- Intended for mmiotrace fault handling, where a page fault on instrumented MMIO access needs enough decode information to log the operation.
- `testmmiotrace.c` is a natural workload generator for the same subsystem, though it does not call this file directly.

## Risks
- The supported opcode set is intentionally incomplete; unsupported instructions return generic classifications or zero values.
- Decoding assumes direct access to instruction bytes and simple ModRM handling; unusual prefixes or addressing modes can be misparsed.
- Architecture-specific register-byte handling around REX/high-byte registers is subtle and easy to break.

## Test/build signals
- There is no dedicated selftest in this file.
- Runtime signal is mostly negative: `mmiotrace: Unknown opcode` or register/width errors indicate unsupported paths.
- Build validation comes from successful compilation for both `__i386__` and 64-bit layouts.
