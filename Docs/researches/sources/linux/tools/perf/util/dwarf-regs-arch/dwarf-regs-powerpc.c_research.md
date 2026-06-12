# Research: sources/linux/tools/perf/util/dwarf-regs-arch/dwarf-regs-powerpc.c

## Purpose

This file provides PowerPC-specific register translation and instruction operand extraction. It supports both generic DWARF register mapping and perf annotation logic that decodes load/store operand registers and offsets from raw PowerPC instructions.

## Important APIs and Data Structures

- Bitfield macros `PPC_OP`, `PPC_RA`, `PPC_RT`, `PPC_RB`, `PPC_D`, and `PPC_DS` extract instruction fields.
- `get_powerpc_regs()` fills an `annotated_op_loc` with source/target registers, optional second register, and D/DS-form memory offset.
- `__get_dwarf_regnum_for_perf_regnum_powerpc()` maps selected `PERF_REG_POWERPC_*` UAPI registers to DWARF numbers.

## Control Flow

Instruction helpers decode RA, RT, RB, and D/DS offsets based on opcode. `get_powerpc_regs()` chooses RA for source operands or RT for target operands, fills RB for multi-register operations, and records a memory offset for non-X-form memory references. Register translation uses a sparse static table, with an explicit special case allowing perf register 0 to map to DWARF 0.

## Dependencies

It includes `errno.h`, `dwarf-regs.h`, and the PowerPC UAPI perf register header. `get_powerpc_regs()` depends on `struct annotated_op_loc` from perf annotation declarations reachable through `dwarf-regs.h`.

## Integration Points

`dwarf-regs.c` uses `__get_dwarf_regnum_for_perf_regnum_powerpc()` for `EM_PPC` and `EM_PPC64`. Annotation/data-type code can use `get_powerpc_regs()` to associate instruction operands with registers and memory offsets.

## Risks

Many PowerPC special registers are listed as TODO and return unsupported. X-form offset handling is not implemented. The sparse-table boundary check uses `>` rather than `>=`, which is fragile for an input equal to the array size. Zero is used as both a real mapping and unsupported sentinel, requiring the explicit `perf_regnum == 0` special case.

## Test and Build Signals

Validation should include GPR mappings, special mapped registers such as MSR/CTR/LINK/XER, unsupported TODO registers, D-form and DS-form offset decoding, and X-form behavior with multi-register operands.
