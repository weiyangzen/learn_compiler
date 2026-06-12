# Research: sources/linux/drivers/gpu/drm/nouveau/nvif/chan.c

## Purpose
Provides generic NVIF GPFIFO channel push-buffer management independent of a specific channel class.

## Important APIs/data structures
Exports `nvif_chan_gpfifo_ctor()`, `nvif_chan_gpfifo_wait()`, `nvif_chan_gpfifo_push()`, `nvif_chan_gpfifo_post()`, and `nvif_chan_dma_wait()`. It operates on `struct nvif_chan`, `struct nvif_push`, GPFIFO ring state, push-buffer pointers, and class-specific `nvif_chan_func` callbacks.

## Control flow
The constructor wires push wait/kick handlers and initializes mapped userd/GPFIFO/push memory. Wait paths first ensure push-buffer room, then poll GPFIFO free space using class-specific GET readers. Kick optionally emits a post semaphore entry, pushes a main-buffer GPFIFO entry, then rings the class-specific kick callback.

## Dependencies
Depends on NVIF channel structures, mapped push/GPFIFO/userd memory, memory barriers in class callbacks, and polling via `udelay()`.

## Integration points
Used by `chan506f`, `chan906f`, and `chanc36f` constructors and by all push macro users submitting commands through NVIF channels.

## Risks
Timeouts are busy-poll based. Incorrect free-space math can overwrite push or GPFIFO rings. Post-size accounting must match class-specific semaphore emit sizes.

## Test/build signals
Runtime validation is command submission under ring wraparound, full GPFIFO, userspace GPFIFO post paths, and timeout handling. Build depends on NVIF channel headers.
