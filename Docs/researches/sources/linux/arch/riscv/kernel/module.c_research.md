# Research: sources/linux/arch/riscv/kernel/module.c

## Purpose
Implements RISC-V ELF relocation handling for kernel modules, including immediate rewriting, PLT/GOT emission, relocation accumulation for composite writes, and final alternative patch application.

## Important APIs/Data Structures
- Numerous relocation handlers such as `apply_r_riscv_branch_rela()`, `apply_r_riscv_call_rela()`, `apply_r_riscv_got_hi20_rela()`, and arithmetic/ULEB handlers.
- `reloc_handlers[]` maps ELF relocation types to direct and optional accumulation handlers.
- Accumulation structures `used_bucket`, `relocation_head`, `relocation_entry`.
- Core functions `apply_relocate_add()` and `module_finalize()`.
- Helper encoders `riscv_insn_rmw()` and `riscv_insn_rvc_rmw()`.

## Control Flow
Module load relocation begins in `apply_relocate_add()`, which iterates each RELA entry, resolves the symbol, derives the relocation value, handles special HI20/LO12 pairing for PC-relative relocations, and then either applies the relocation directly or queues it into a location-based accumulation hash table for later combined writes. After all entries are processed, `process_accumulated_relocations()` walks the used buckets, replays queued ADD/SUB/SET/ULEB operations into a temporary buffer, and commits the final value with overflow-aware accumulation handlers. `module_finalize()` then looks for a `.alternative` section and applies runtime alternatives to module text.

## Dependencies
Depends on ELF/module loader infrastructure, the arch section preparation from `module-sections.c`, RISC-V instruction encoding rules, and architecture alternative patching support.

## Integration Points
This is the main relocation engine behind module load on RISC-V. It calls `module_emit_got_entry()`/`module_emit_plt_entry()` from `module-sections.c` and later invokes `apply_module_alternatives()` for module-specific alternative patches.

## Risks
- RISC-V relocation semantics are wide and subtle; a bug in any handler can corrupt executable text or data at module load time.
- HI20/LO12 pairing logic relies on scanning nearby relocations and assumes certain linker-emission behavior.
- Error exits after partial accumulation need care; malformed modules can stress cleanup paths.

## Test/Build Signals
- Runtime loader diagnostics identify unknown symbols, relocation types, or missing HI20 matches.
- `module_finalize()` applying `.alternative` data is the last architecture-specific module-load signal.
