# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/fifo/ucgrp.c

## Purpose
Implements the user-facing FIFO channel-group object. It validates NVIF channel-group creation arguments, resolves the target runlist and VMM, creates an `nvkm_cgrp`, exposes channel child classes, and releases the channel-group reference on destruction.

## Important APIs/Data Structures
`struct nvkm_ucgrp` wraps `struct nvkm_object` and an `nvkm_cgrp *`. `nvkm_ucgrp_new()` is the public constructor declared in `priv.h`. `nvkm_ucgrp_sclass()` exposes the FIFO channel class from `fifo->func->chan.user`, and `nvkm_ucgrp_chan_new()` creates child channels by calling `nvkm_uchan_new()` for the group's runlist/FIFO.

## Control Flow
Construction validates `union nvif_cgrp_args` version and name length, finds the requested runlist, resolves the client VMM with `nvkm_uvmm_search()`, allocates the wrapper object, constructs the NVKM object, calls `nvkm_cgrp_new()` with the provided name and VMM, stores the resulting CGID back into the argument block, and unreferences the VMM. Sclass enumeration returns one child channel class when the FIFO advertises one. Destruction unreferences the `nvkm_cgrp`.

## Dependencies
Depends on FIFO private declarations, channel-group and runlist headers, MMU user VMM lookup, and `nvif/if0021.h` argument definitions.

## Integration Points
This file is the NVIF entry point for user-created channel groups. It bridges client object handles and VMMs into internal `nvkm_cgrp` scheduling objects and delegates channel creation to `uchan.c`.

## Risks
Argument validation must keep `namelen` and `argc` aligned or names can be malformed. Runlist lookup by index rejects invalid runlists but assumes the chosen runlist supports user groups. Object construction stores `*pobject` before `nvkm_cgrp_new()` completes, so error cleanup relies on normal object teardown paths.

## Test/Build Signals
Build requires NVIF channel-group definitions and `nvkm_cgrp_new()`. Runtime signals include successful channel-group creation, returned CGID, child channel class enumeration, VMM reference release on errors, and clean cgrp unref on object destruction.
