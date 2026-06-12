# Research: sources/linux/drivers/gpu/drm/nouveau/nvif/chan906f.c

## Purpose
Adds 906F-class channel support with semaphore-backed post tracking for GPFIFO and push-buffer GET pointers.

## Important APIs/data structures
Exports `nvif_chan906f_ctor_()`, `nvif_chan906f_ctor()`, `nvif_chan906f_gpfifo_post()`, `nvif_chan906f_gpfifo_read_get()`, and `nvif_chan906f_read_get()`. Constants define packed GPFIFO/push-buffer pointer bit fields and semaphore release size.

## Control flow
Constructor delegates generic GPFIFO setup and stores mapped semaphore memory/address. Semaphore release emits NV906F methods into the push buffer. Post writes a packed GPFIFO pointer and push-buffer pointer to the semaphore; GET readers unpack the same word from mapped semaphore memory.

## Dependencies
Depends on `chan506f` GPFIFO push/kick helpers, `nvif/push906f.h`, `cl906f`, semaphore memory mapping, and generic channel wait/kick code.

## Integration points
Used for Kepler/Fermi-style channels and as a base constructor for C36F channels.

## Risks
The bit packing limits GPFIFO size to 1 MiB and main push buffer to 64 KiB. Post-size accounting must match emitted methods or generic push wait will reserve too little room.

## Test/build signals
Test post-enabled command submission, semaphore GET updates, ring wraparound, and timeout behavior. Build verifies NV906F method macros.
