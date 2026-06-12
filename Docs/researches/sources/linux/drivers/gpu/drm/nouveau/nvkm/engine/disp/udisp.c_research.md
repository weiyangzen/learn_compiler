# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/udisp.c

## Purpose
Implements the root user display object for `nvkm_disp`, exposing connector, output, head, and generation-specific display channel classes to NVIF clients. It also returns masks identifying available connectors, outputs, and heads.

## Important APIs and Data Structures
Important APIs are `nvkm_udisp_new`, `nvkm_udisp_sclass`, and `nvkm_udisp_dtor`. It operates on `struct nvkm_disp`, `struct nvkm_conn`, `struct nvkm_outp`, `struct nvkm_head`, `struct nvkm_oclass`, `struct nvkm_object`, and `union nvif_disp_args`. The object function table `nvkm_udisp` supplies destructor and subclass enumeration callbacks.

## Control Flow
Creation validates ABI version 0, enforces one active display client object using `disp->client.lock`, constructs `disp->client.object`, and fills `conn_mask`, `outp_mask`, and `head_mask` by walking the display lists. Subclass enumeration first exposes `NVIF_CLASS_CONN`, `NVIF_CLASS_OUTP`, and `NVIF_CLASS_HEAD`, then delegates remaining indices to `disp->func->user`, allowing each display generation to publish its channel classes.

## Dependencies
Dependencies are local display headers `priv.h`, `conn.h`, `head.h`, `outp.h`, NVIF class definitions, and the `if0010` display ABI. It depends on generation-specific `disp->func->user` tables such as the TU102 table in `tu102.c`.

## Integration Points
`nvkm_udisp_new` is the parent object for connector, output, and head user objects implemented in `uconn.c`, `uoutp.c`, and `uhead.c`. It is also the bridge from a display engine's internal lists to user-visible object IDs and class constructors. The destructor clears `disp->client.object.func` so userspace can reopen the display object later.

## Risks
The single-client object model returns `-EBUSY` for concurrent root display users. Mask fields assume connector, output, and head indices fit within the NVIF mask width. Incorrect `disp->func->user` termination or indexing would expose invalid class entries or hide supported channels.

## Test and Build Signals
Build signals are resolution of NVIF display ABI types and the three user-object constructors. Runtime signals are accurate masks, successful subclass enumeration, and expected class creation for display channels on each GPU generation.
