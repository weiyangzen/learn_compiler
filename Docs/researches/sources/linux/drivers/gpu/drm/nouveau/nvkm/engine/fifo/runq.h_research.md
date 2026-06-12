# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/fifo/runq.h

## Purpose
Defines the FIFO runqueue/PBDMA abstraction and its generation-specific callback interface.

## Important APIs/Data Structures
`struct nvkm_runq` stores a `struct nvkm_runq_func` pointer, parent FIFO, PBDMA/runqueue ID, and list node. `struct nvkm_runq_func` provides optional callbacks for init, interrupt handling, interrupt bit names, context-not-valid handling, and idle detection. The header declares `nvkm_runq_new()` and `nvkm_runq_del()`, list iteration macros, and logging helpers.

## Control Flow
There is no executable logic beyond macros. Callers iterate over `fifo->runqs` using `nvkm_runq_foreach()` or conditional iteration and dispatch through `runq->func`.

## Dependencies
Includes `core/os.h` for kernel/NVKM base types and forward-declares `struct nvkm_runl`. It depends on list support and the parent FIFO type being visible to implementation files.

## Integration Points
Used by `runq.c`, runlist recovery, and newer FIFO interrupt paths. Generation files such as GK104/GV100/TU102 provide `nvkm_runq_func` tables that are attached by `nvkm_runq_new()`.

## Risks
The interface is intentionally callback-heavy, so missing `idle` or `intr` functions change recovery and interrupt behavior. Logging macros dereference parent FIFO and subdevice state, requiring valid object lifetime.

## Test/Build Signals
Build signals include successful inclusion by runqueue users and type-correct callback tables. Runtime signals include idle checks during recovery, PBDMA interrupts handled by the expected generation callback, and stable runqueue list iteration.
