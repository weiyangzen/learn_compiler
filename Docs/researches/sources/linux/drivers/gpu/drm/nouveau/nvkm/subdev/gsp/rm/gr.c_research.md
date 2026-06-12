# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/gr.c

## Purpose
`gr.c` constructs the generic RM-backed graphics engine object and wires its lifecycle to versioned RM GR APIs.

## Important APIs/Data Structures
`nvkm_rm_gr_new` allocates `struct r535_gr`, calls the RM API constructor, and exposes an `nvkm_gr`. `nvkm_rm_gr_init` and `nvkm_rm_gr_fini` coordinate with FIFO pause/start around graphics initialization and teardown.

## Control Flow
Init pauses FIFO, calls the base GR init, and restarts FIFO. Fini similarly pauses FIFO around base GR fini. Construction delegates actual graphics object setup to `rm->api->gr->ctor`.

## Dependencies
It depends on `gr.h`, FIFO helpers, NVKM graphics engine internals, and the selected RM API's GR constructor.

## Integration Points
It bridges NVKM graphics engine lifecycle with GSP-RM-provided graphics implementation.

## Risks
FIFO pause/start ordering is critical for channel safety during graphics lifecycle changes. RM API constructor failure prevents graphics engine availability.

## Test/Build Signals
Runtime signals include successful GR engine creation, FIFO pause/start around init/fini, and graphics channel allocation through RM.
