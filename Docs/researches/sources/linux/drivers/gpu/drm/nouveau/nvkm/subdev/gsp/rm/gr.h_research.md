# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/gr.h

## Purpose
`gr.h` defines private structures for the R535 RM-backed graphics engine and graphics channel state.

## Important APIs/Data Structures
`R515_GR_MAX_CTXBUFS` fixes the maximum context-buffer count. `struct r535_gr_chan` stores an NVKM object and associated RM channel object. `struct r535_gr` extends `nvkm_gr` with context buffer mappings and zcull information. It declares `r535_gr_get_ctxbuf_info`.

## Control Flow
There is no executable flow. R535 graphics code populates and consumes these structures during oneinit, channel construction, and teardown.

## Dependencies
It depends on `engine.h`, NVKM object/gr structures, and RM context-buffer definitions.

## Integration Points
It is shared between generic RM GR construction and R535-specific GR implementation.

## Risks
Context-buffer array sizing must match RM-reported data. Incorrect zcull/context metadata can break graphics channel setup.

## Test/Build Signals
Runtime signal is successful GR oneinit and channel creation with valid context-buffer information.
