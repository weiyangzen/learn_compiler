# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/instmem/priv.h

## Purpose
Defines the private instmem ABI shared by instance-memory backends and the common instmem core. It centralizes backend operations, shared constructors, suspend/resume helpers, RM/GSP constructors, and the internal instobj wrapper.

## Important APIs/Data Structures
The main data structure is `struct nvkm_instmem_func`, with callbacks for destruction, one-time init, suspend/resume, fini, raw `rd32/wr32`, memory allocation/wrapping, zeroing policy, and BAR0-window programming. `struct nvkm_instobj` embeds `struct nvkm_memory`, list linkage, preservation state, and a suspend image pointer.

## Control Flow
Backend source files instantiate `nvkm_instmem_func` tables and call `nvkm_instmem_ctor()`. Object constructors call `nvkm_instobj_ctor()`, and suspend/resume paths use `nvkm_instobj_save()` and `nvkm_instobj_load()` through the declarations here.

## Dependencies
Depends on public `subdev/instmem.h` and `core/memory.h`. It declares cross-file helpers from NV04, NV50, and R535-backed implementations.

## Integration Points
This header is the integration layer between generation-specific instmem files and the generic Nouveau memory object API. It also exposes the NV50 allocation/wrap helpers to later chip implementations that inherit the NV50 model.

## Risks
Callback contract drift is the main risk: all backends must satisfy the common instmem lifecycle even if some callbacks are NULL. `struct nvkm_instobj` fields are manipulated by both common and backend code, so list and preservation semantics must remain consistent.

## Test/Build Signals
Build signals are broad: any signature mismatch across instmem backends, base code, or R535 implementation fails at compile time. Runtime signals are backend callbacks being invoked through the common subdev lifecycle without NULL dereferences.
