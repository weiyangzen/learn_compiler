# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf100.c

## Purpose
Implements the base GF100/Fermi graphics context generator. It defines large MMIO, indirect-command, and method initialization packs, reusable helper callbacks for context buffer patching and floorsweeping, and the full context generation sequence used directly by GF100 and inherited by many later GPUs.

## Important APIs/Data Structures
Exports many `gf100_grctx_init_*` arrays and `gf100_grctx_pack_*` packs for hub, GPC, ZCULL, TPC, indirect command, and method initialization. Exports helpers such as `gf100_grctx_patch_wr32()`, `gf100_grctx_generate_main()`, `gf100_grctx_generate()`, buffer setup callbacks, attribute buffer sizing, floorsweep helpers, ROP mapping, alpha/beta tables, and `gf100_grctx`. `gf100_grctx` is the base `struct gf100_grctx_func` used by GF100 engines.

## Control Flow
`gf100_grctx_generate()` powers on FE/PGRAPH context logic, optionally toggles generation-specific gates, resets FECS, initializes SCC RAM, allocates and maps temporary context memory, writes context pointers into the channel instance, makes the channel current, invokes `grctx->main()`, triggers context unload or firmware golden-save, copies generated context data into `gr->data`, and cleans up mappings. `gf100_grctx_generate_main()` applies MMIO packs, waits idle, patches pagepool/bundle/attribute buffers, performs floorsweep programming, emits indirect command and method packs, restores timeout state, and waits idle again.

## Dependencies
Depends on `ctxgf100.h`, framebuffer, MC, timer, FIFO, FECS helpers, VMM/memory APIs, and GF100 GR internals such as `gf100_gr_mmio()`, `gf100_gr_icmd()`, `gf100_gr_mthd()`, and topology fields in `struct gf100_gr`.

## Integration Points
This is the foundational context generator for GF100-derived files. Later files reuse its packs and callbacks or override selected fields in their own `gf100_grctx_func` instances. It integrates with channel instance memory, FECS firmware/non-firmware paths, and FIFO context switching through the generated golden context.

## Risks
The file is dominated by hardware register tables where single-value mistakes can break rendering or context switching. Context generation has multiple timeout paths and a non-firmware path that fakes a context switch interrupt. Attribute/ROP/floorsweep math depends on accurate GPC/TPC/SM topology. Temporary memory mapping and cleanup must unwind correctly on errors.

## Test/Build Signals
Build signals include all exported packs and helpers resolving for derivative context files. Runtime signals include successful golden context generation, no `-EBUSY` FECS/context unload failures, valid `gr->data` allocation, idle waits completing, and graphics workloads surviving context switches on GF100-family GPUs.
