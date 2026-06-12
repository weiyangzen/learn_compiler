# Research: sources/linux/drivers/gpu/drm/tidss/tidss_dispc.h

## Purpose
Declares the DISPC hardware interface used by the rest of TIDSS. It exposes feature descriptions, SoC revision identifiers, bus types, errata flags, plane/video-port capability structures, and public functions for programming display controller state.

## Important APIs/Data Structures
Important data structures are `struct dispc_features`, `struct dispc_features_scaling`, `struct dispc_vid_info`, `struct tidss_vp_feat`, `struct tidss_plane_feat`, and `struct dispc_errata`. It declares the external feature tables such as `dispc_k2g_feats` and `dispc_j721e_feats`. Function declarations cover IRQ, VP, plane, clock, runtime PM, OLDI, and init/remove operations.

## Control Flow
This header has no runtime flow, but it defines the contract: platform matching selects one feature table, `dispc_init` creates the opaque `struct dispc_device`, and KMS/IRQ/OLDI code then calls typed helpers rather than touching DISPC internals directly.

## Dependencies
Includes DRM color management definitions and `tidss_drv.h` for `struct tidss_device`, `dispc_irq_t`, and TIDSS constants.

## Integration Points
Used by TIDSS driver, KMS, plane, IRQ, CRTC, OLDI, and DISPC implementation files. It is the central boundary between DRM object code and register programming.

## Risks
Feature table fields must stay synchronized with device tree resource and clock names. Adding a new SoC revision requires updating enum handling in implementation switch statements. The opaque `dispc_device` limits misuse but makes this API the main compatibility surface.

## Test/Build Signals
Compile failures will catch missing declarations, unknown DRM types, or incomplete enum handling at users. Runtime validation comes from successful platform match, modeset init, and hardware operation through these APIs.
