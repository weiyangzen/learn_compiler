# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxnv40.c

## Purpose
`ctxnv40.c` implements NV40-era PGRAPH context program generation and context-value initialization. Unlike the later GF100-style table files, it builds a small context-program instruction stream and default context memory image using helper macros from `ctxnv40.h`.

## Important APIs/Data Structures
- CP flag and opcode macros define the NV40 context-program instruction encoding: flags for save/load/idle states, `CP_CTX`, `CP_LOAD_SR`, `CP_BRA`, `CP_WAIT`, `CP_SET`, `CP_END`, and magic load opcodes.
- `nv40_gr_vs_count()` maps chipset IDs to vertex shader unit counts.
- `enum cp_label` names branch targets used by the generated context program.
- Constructor helpers include `nv40_gr_construct_general`, `nv40_gr_construct_state3d`, `nv40_gr_construct_state3d_2`, `nv40_gr_construct_state3d_3`, and `nv40_gr_construct_shader`.
- `nv40_grctx_generate()` emits the full save/load context program and advances context-value positions.
- `nv40_grctx_fill()` writes default context values into a GPU object.
- `nv40_grctx_init()` allocates a temporary program buffer, generates code, writes it to hardware registers `0x400324/0x400328`, and returns context size.

## Control Flow
Generation is two-pass by mode. In program mode, `cp_*` helpers append instructions to `ctx->ucode` and track labels. In value mode, constructor calls advance the same context layout but `gr_def()` writes default values into `ctx->data`. The generated program first branches between save and load setup, handles auto/user load and save flags, emits general state transfer, optional 3D state blocks, per-shader state, then clears pending flags and ends.

## Dependencies
- Includes `ctxnv40.h` for `struct nvkm_grctx` and inline context-program helpers.
- Includes `nv40.h` for NV40 class/chip helpers such as `nv44_gr_class()`.
- Uses kernel allocation (`kmalloc`, `kfree`, `GFP_KERNEL`) and Nouveau MMIO/GPU-object helpers (`nvkm_wr32`, `nvkm_wo32`).

## Integration Points
- `nv40_grctx_init()` is the hardware initialization entry point for uploading the context program and reporting context memory size.
- `nv40_grctx_fill()` is the context memory initialization entry point.
- The constructors integrate chipset-specific behavior through `device->chipset`, `nv44_gr_class()`, and `nv40_gr_vs_count()`.

## Risks
- The file intentionally omits some NVIDIA context-program conditions, documented in the leading comment; hardware edge cases may still exist.
- Label patching and fixed `ctxprog_max = 256` make program length sensitive to constructor changes.
- Context memory offsets for shader state are chipset-specific and manually calculated; mistakes can corrupt per-VS defaults.
- Direct use of magic opcodes and registers means changes are difficult to validate by inspection alone.

## Test/Build Signals
- Build should ensure CP macros are visible before `ctxnv40.h` inline helpers are compiled in this translation unit.
- Runtime validation should confirm `nv40_grctx_init()` returns success, writes a bounded context program, and reports a plausible `*size`.
- Hardware tests should include NV40/NV44-class channel creation, context save/load, 3D state restore, and vertex shader state defaults.
