# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/base.c

## Purpose
Provides the common NVKM graphics engine wrapper. It adapts `struct nvkm_gr_func` callbacks to the generic `nvkm_engine_func` interface and exposes helper APIs for context-switch control, unit queries, TLB flush, tiling, class enumeration, channel class creation, lifecycle, reset, interrupt, and nonstall handling.

## Important APIs/Data Structures
Exports `nvkm_gr_ctor()`, `nvkm_gr_ctxsw_inst()`, `nvkm_gr_ctxsw_resume()`, `nvkm_gr_ctxsw_pause()`, `nvkm_gr_units()`, and `nvkm_gr_tlb_flush()`. The static `nvkm_gr` engine function table maps generic engine operations to GR-specific callbacks. `nvkm_gr_oclass_get()` enumerates object classes through either `gr->func->object_get` or `gr->func->sclass`.

## Control Flow
Construction stores the GR function table and calls `nvkm_engine_ctor()`. Generic engine lifecycle calls enter static wrappers, which check optional GR callbacks and either dispatch or return default success/error values. FIFO class enumeration calls `nvkm_gr_oclass_get()`; channel class creation calls `nvkm_gr_cclass_new()`, which delegates to `gr->func->chan_new()` if present.

## Dependencies
Depends on GR private definitions and public FIFO channel integration through `engine/fifo.h`. It uses the generic NVKM engine framework and GR-specific function table definitions from included headers.

## Integration Points
This file is the common integration layer between graphics engines and the broader NVKM engine/FIFO framework. FIFO user-channel code reaches GR class enumeration through `engine->func->fifo.sclass`, and engine reset/recovery paths call the generic engine operations backed here.

## Risks
Optional callback defaults are meaningful: missing `reset` returns `-ENOSYS`, missing `tlb_flush` returns `-ENODEV`, and missing `nonstall` returns `-EINVAL`. Class enumeration must return counts consistently or user class walking can skip or duplicate classes. The wrappers assume `device->gr` or `engine` objects remain valid during calls.

## Test/Build Signals
Build signals are successful linkage with GR private/public structures. Runtime signals include GR engine construction, class enumeration for FIFO channels, interrupt dispatch, reset behavior during FIFO recovery, and context-switch pause/resume helpers returning expected status.
