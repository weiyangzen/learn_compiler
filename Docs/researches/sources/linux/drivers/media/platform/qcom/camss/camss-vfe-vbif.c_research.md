# Research: sources/linux/drivers/media/platform/qcom/camss/camss-vfe-vbif.c

## Purpose

This file contains the VFE VBIF helper implementation. VBIF is a bus-interface block adjacent to VFE, and this helper applies fixed sorting settings through a small register write API.

## Important APIs/Data Structures

- `vfe_vbif_write_reg()` writes a value to `vfe->vbif_base + reg` using `writel_relaxed()`.
- `vfe_vbif_apply_settings()` programs `VBIF_FIXED_SORT_EN` and `VBIF_FIXED_SORT_SEL0` with fixed constants and returns success.
- The only data dependency is `struct vfe_device`, specifically its `vbif_base` MMIO pointer.

## Control Flow

When called by a VFE hardware path that has `has_vbif` resources, `vfe_vbif_apply_settings()` performs two register writes: it enables fixed sort on a mask of clients and selects the fixed sort ordering. There is no readback, polling, conditional logic, or rollback.

## Dependencies

The file includes Linux I/O helpers and CAMSS/VFE headers. It assumes `msm_vfe_subdev_init()` has already mapped the named VBIF resource into `vfe->vbif_base` when the resource table marks the VFE as having VBIF.

## Integration Points

The exported helpers are declared in `camss-vfe-vbif.h` for use by VFE hardware-generation files. This file does not register entities or ops by itself; it is a low-level utility called during hardware setup by code outside this specific file.

## Risks

The settings are hard-coded, so applying them to an incompatible VBIF layout could program unrelated registers. There is no null check for `vbif_base`, so callers must only invoke the helper after successful VBIF mapping. The relaxed writes lack ordering or readback, so callers that require strict ordering around subsequent VFE bus traffic may need barriers elsewhere.

## Test/Build Signals

Build signals are symbol resolution for callers that include `camss-vfe-vbif.h`. Runtime signals include successful probe on resources with `has_vbif`, absence of MMIO faults, and stable VFE DMA behavior under capture workloads after the fixed sort registers are applied.
