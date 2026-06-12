# Research: sources/linux/arch/x86/math-emu/load_store.c

## Purpose
Implements most x87 memory-format load/store instructions for the software emulator, including integer, floating-point, BCD, environment, and save/restore forms.

## Important APIs/Data Structures
The main entry point is `FPU_load_store(u_char type, fpu_addr_modes addr_modes, void __user *data_address)`. Supporting tables `type_table[]`, `data_sizes_16[]`, and `data_sizes_32[]` map a compact instruction-type index to stack behavior and operand byte size.

## Control Flow
The function first validates segment access size for protected-mode forms, then uses `type_table[]` to decide whether the opcode needs `st(0)`, a push slot, or is illegal. It dispatches on `type` to call the appropriate `FPU_load_*`, `FPU_store_*`, `fldenv`, `fstenv`, `fsave`, `FPU_frstor`, or control/status-word access path, handling pop-on-success semantics for the `...p` stores and temporary rounding-mode changes for `fisttp`.

## Dependencies
Depends on uaccess, tag/stack helpers, the many register-format conversion/load/store routines declared in `fpu_proto.h`, and status/control-word state.

## Integration Points
`fpu_entry.c` delegates most memory-form opcodes with odd-byte opcodes here. This file is therefore the format/encoding bridge between effective-address decoding and the deeper numeric conversion back ends.

## Risks
The compact type encoding is efficient but easy to misuse. A wrong size table entry or pop-on-success decision would break architectural state, and environment save/restore paths are especially sensitive because they transfer bulk emulator state across the user boundary.

## Test/Build Signals
No tests are embedded. Internal error codes `0x140` and `0x141` act as runtime assertions for impossible dispatch states; otherwise validation is through successful subsystem operation and matching prototype coverage.
