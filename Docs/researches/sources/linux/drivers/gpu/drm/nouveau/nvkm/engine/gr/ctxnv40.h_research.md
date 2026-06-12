# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxnv40.h

## Purpose
`ctxnv40.h` defines the NV40 context-generation state object and inline mini-assembler helpers used by `ctxnv40.c`. It abstracts emission of context-program instructions, label patching, context-memory position tracking, and default value writes.

## Important APIs/Data Structures
- `struct nvkm_grctx` holds the target device, generation mode, program buffer, context data GPU object, program length/capacity, current context register, branch labels, and current/base context-value positions.
- Mode enum values `NVKM_GRCTX_PROG` and `NVKM_GRCTX_VALS` select whether helpers emit program instructions or write context values.
- `cp_out()` appends one instruction in program mode and bounds-checks against `ctxprog_max`.
- `cp_lsr()`, `cp_ctx()`, `cp_pos()`, and `gr_def()` manage context transfer instructions and value offsets.
- `cp_name()` records a label and patches earlier unresolved branch placeholders.
- `_cp_bra()`, `_cp_wait()`, and `_cp_set()` implement branch, wait, and flag-set instructions, wrapped by macro forms `cp_bra`, `cp_cal`, `cp_ret`, `cp_wait`, and `cp_set`.

## Control Flow
Callers build a context layout by invoking inline helpers in a fixed order. In program mode, helpers emit CP opcodes and patch labels. In value mode, emission helpers become no-ops while `cp_ctx()` and `cp_pos()` still maintain offsets; `gr_def()` writes default values into the GPU object at offsets derived from the latest context-register range.

## Dependencies
- Includes `<core/gpuobj.h>` for `struct nvkm_gpuobj` and `nvkm_wo32()`.
- Relies on CP opcode and flag macros being defined by the including C file before the inline helpers are used.
- Uses `BUG_ON()` to enforce program-buffer capacity.

## Integration Points
- Designed specifically for `ctxnv40.c` and its CP macro definitions.
- The `struct nvkm_grctx` layout is the shared state passed through all NV40 constructor helpers.
- `gr_def()` integrates generated context layout with actual GPU-object writes.

## Risks
- The header depends on include order: CP opcode/flag macros are not defined in the header itself.
- `cp_name()` patches unresolved branches by scanning existing instructions for a placeholder encoding; changes to branch encoding must preserve this contract.
- `cp_ctx()` stores context value positions globally in the state object, so callers must preserve exact call ordering across program and value passes.
- `BUG_ON()` turns context-program overflow into a hard kernel failure.

## Test/Build Signals
- Build coverage must include this header through a C file that defines all required CP macros first.
- Runtime signal is successful two-mode generation: program emission and matching context-value initialization.
- Edge validation should watch for program length reaching `ctxprog_max`, bad branch targets, and incorrect default-value offsets.
