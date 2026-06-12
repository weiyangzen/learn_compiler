# Research: sources/linux/drivers/gpu/drm/tidss/tidss_drv.h

## Purpose
Defines the top-level TIDSS private device object, global sizing constants, IRQ status type, and runtime PM helper prototypes.

## Important APIs/Data Structures
`struct tidss_device` embeds `struct drm_device` and stores the platform `device`, selected `dispc_features`, DISPC pointer, external VP clock flags, arrays of CRTCs, planes, OLDI bridges, IRQ number, IRQ lock, and IRQ mask. `to_tidss()` converts from DRM device to private object.

## Control Flow
The header has no runtime logic. Probe populates this structure, KMS appends planes/CRTCs, OLDI appends bridges and external clock flags, and IRQ code reads the arrays and mask.

## Dependencies
Includes Linux spinlocks and DRM device declarations. It forward-declares `struct tidss_oldi` and relies on DISPC feature definitions from other headers when included together.

## Integration Points
Shared by every TIDSS file in this subset. It is the private state contract between platform, KMS, DISPC, OLDI, plane, encoder, and IRQ code.

## Risks
Fixed array bounds are tied to `TIDSS_MAX_PORTS`, `TIDSS_MAX_PLANES`, and `TIDSS_MAX_OLDI_TXES`; feature tables must not exceed them. IRQ state is protected by `irq_lock`, and callers must respect that.

## Test/Build Signals
Build verifies structural access in all TIDSS units. Runtime signs are correct counts for created CRTCs, planes, and OLDIs and stable IRQ mask updates.
