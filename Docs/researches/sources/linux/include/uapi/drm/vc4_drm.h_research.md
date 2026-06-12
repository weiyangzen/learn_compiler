# Research: sources/linux/include/uapi/drm/vc4_drm.h

## Purpose
This header defines the Broadcom VC4 DRM UAPI for the older VideoCore IV 3D engine. It provides command-list submission, sequence and BO waits, BO and shader BO creation, hang-state capture, parameter queries, tiling, BO labeling, memory advice, and performance monitoring.

## Important APIs/Data Structures
The ioctl set includes `SUBMIT_CL`, `WAIT_SEQNO`, `WAIT_BO`, `CREATE_BO`, `MMAP_BO`, `CREATE_SHADER_BO`, `GET_HANG_STATE`, `GET_PARAM`, `SET_TILING`, `GET_TILING`, `LABEL_BO`, `GEM_MADVISE`, and perfmon create/destroy/get-values. The main submission struct is `drm_vc4_submit_cl`, with user pointers for bin command lists, shader records, uniforms, and BO handles plus RCL surface descriptors. Other key structs are `drm_vc4_submit_rcl_surface`, wait/create/mmap structs, `drm_vc4_create_shader_bo`, hang-state records, tiling records, label/madvise records, and perfmon records.

## Control Flow
Userspace builds VC4 command and shader state in normal memory because the hardware lacks an MMU and the kernel must copy and validate accesses before storing commands in a GPU BO. A submit describes binning CL data, shader records, uniforms, referenced BOs, render target surfaces, tile bounds, clear values, ordering flags, optional perfmon, and in/out syncobjs. Completion is reported through a seqno and optional syncobj. Userspace can wait by seqno or by BO, query parameters, create immutable shader BOs, capture hang state, set tiling, label BOs, and use madvise to manage purgeable memory.

## Dependencies
The header includes `drm.h` and depends on DRM GEM handles, syncobj handles, fixed-width UAPI types, VC4 packet validation rules, and DRM format modifier semantics for tiling. It also relies on hardware-specific performance counter IDs.

## Integration Points
VC4 integrates with Mesa command emitters, DRM GEM mmap, debug tooling through hang-state and labels, purgeable BO memory management through madvise, and performance counter tooling. Shader BO creation is an explicit security integration point because executable shader storage cannot be mutable via mmap.

## Risks
The main risk is command validation: userspace supplies raw command, shader-record, uniform, and BO-index streams. Shader BO immutability is security-sensitive. RCL surface indices, tile bounds, clear flags, and fixed render order must be validated against BO arrays and framebuffer dimensions. Perfmon values require userspace to synchronize explicitly before reading.

## Test/Build Signals
Signals include UAPI header compilation, Mesa/libdrm build coverage, submit validation tests for BO indices and shader records, wait-by-seqno and wait-by-BO tests, shader BO immutability tests, hang-state sizing behavior, tiling modifier round trips, madvise retained-state checks, and perfmon create/read coverage.
