# Research: sources/linux/arch/arm/probes/uprobes/core.h

## Purpose
This header exposes the ARM uprobe decoder entry points and action table shared between `core.c` and `actions-arm.c`. It is the small contract layer for ARM-specific instruction handling.

## Important APIs/data structures
- Decoder callback prototypes:
  - `uprobe_decode_ldmstm()`
  - `decode_ldr()`
  - `decode_rd12rn16rm0rs8_rwflags()`
  - `decode_wb_pc()`
  - `decode_pc_ro()`
- `extern const union decode_action uprobes_probes_actions[]`: exported action table consumed by the ARM probe decoder.

## Control flow
No executable logic. At compile time it lets `core.c` call into decoder helpers defined in `actions-arm.c`, and lets `actions-arm.c` expose the decode-action table used by probe analysis.

## Dependencies
- Depends on probe decoder types like `probes_opcode_t`, `struct arch_probes_insn`, `struct decode_header`, and `union decode_action` being visible from the including translation unit.
- Uses `bool` in `decode_wb_pc()`.

## Integration points
- Included by both `core.c` and `actions-arm.c`.
- Sits between ARM generic decoder code and ARM uprobe-specific instruction rewriting.

## Risks
- The header assumes callers included prerequisite decoder type definitions first; include-order mistakes would cause compile failures.
- Any prototype drift would desynchronize decoder callbacks from the action table consumers.

## Test/build signals
- Build-only artifact; success is clean compilation of the ARM uprobe backend.
- Link errors or type mismatches would indicate contract drift across the backend.
