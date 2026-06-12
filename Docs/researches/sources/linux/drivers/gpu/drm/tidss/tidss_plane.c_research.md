# Research: sources/linux/drivers/gpu/drm/tidss/tidss_plane.c

## Purpose
Implements TIDSS DRM plane objects, atomic validation/update/enable/disable hooks, plane property setup, and plane error IRQ reporting.

## Important APIs/Data Structures
Public APIs are `tidss_plane_create` and `tidss_plane_error_irq`. `struct tidss_plane` wraps `struct drm_plane` and stores the hardware plane ID. Helper function tables select normal or primary-plane behavior; primary planes expose DMA scanout buffer retrieval.

## Control Flow
Atomic check handles disabled planes, runs DRM plane-state checks, validates chroma subsampling alignment, and delegates hardware limits to `dispc_plane_check` when visible. Atomic update disables invisible planes or calls `dispc_plane_setup`. Enable/disable toggles hardware plane enable. Creation initializes a universal plane, adds helpers, and creates zpos, color, alpha, and blend-mode properties.

## Dependencies
Uses DRM atomic, blend, framebuffer, GEM DMA, format, and plane helpers plus local CRTC, DISPC, and driver APIs.

## Integration Points
Created by `tidss_kms.c` for primary and overlay planes. DISPC performs the actual register programming and IRQ code calls `tidss_plane_error_irq` for FIFO underflow.

## Risks
Subsampled formats require aligned source coordinates and widths. Lite hardware planes cannot scale. Property defaults must match DISPC CSC expectations. Error path cleanup manually frees the plane wrapper.

## Test/Build Signals
Expected signals include plane creation, successful atomic checks for supported formats/scaling, correct zpos ordering, and no underflow logs during normal scanout.
