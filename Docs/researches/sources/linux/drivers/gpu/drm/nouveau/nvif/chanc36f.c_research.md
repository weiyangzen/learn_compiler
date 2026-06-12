# Research: sources/linux/drivers/gpu/drm/nouveau/nvif/chanc36f.c

## Purpose
Implements C36F-class channel support with usermode doorbell kick and updated semaphore release packet format.

## Important APIs/data structures
Exports `nvif_chanc36f_ctor()`. Static `nvif_chanc36f` function table reuses 906F GET/post readers and 506F GPFIFO push while overriding kick and semaphore release. It stores `nvif_user` and doorbell token in `nvif_chan`.

## Control flow
Constructor delegates `nvif_chan906f_ctor_()`, then records usermode doorbell state. Kick writes the GPFIFO PUT pointer, flushes BAR1 writes with a barrier and readback, then calls the usermode doorbell callback. Semaphore release emits NVC36F address, payload, and execute methods.

## Dependencies
Depends on `nvif/user.h`, usermode object mapping, `push906f` helpers, `clc36f` method macros, and shared channel helpers.

## Integration points
Used by newer GPU channel setup where doorbells are required instead of only userd PUT writes.

## Risks
Doorbell ordering is sensitive: BAR1 writes must be visible before ringing. Semaphore release size differs from 906F and must stay synchronized with generic post accounting.

## Test/build signals
Runtime signs are successful command submission on C36F hardware, doorbell-triggered progress, and semaphore post updates. Build checks NVC36F macros.
