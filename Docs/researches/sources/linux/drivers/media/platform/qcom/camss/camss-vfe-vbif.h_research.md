# Research: sources/linux/drivers/media/platform/qcom/camss/camss-vfe-vbif.h

## Purpose

This header exposes the small VFE VBIF programming interface to VFE hardware implementation files.

## Important APIs/Data Structures

- `vfe_vbif_write_reg(struct vfe_device *vfe, u32 reg, u32 val)` is the generic VBIF MMIO write helper.
- `vfe_vbif_apply_settings(struct vfe_device *vfe)` applies the file's fixed VBIF sorting configuration.
- `struct vfe_device` is included through `camss-vfe.h` and carries the mapped `vbif_base`.

## Control Flow

Callers include this header, ensure the VFE resource has a valid VBIF mapping, and then either write individual VBIF registers or apply the default settings helper during hardware setup. The header itself only declares the call surface.

## Dependencies

The header depends on `camss-vfe.h` for `struct vfe_device` and on standard kernel integer types included through the surrounding CAMSS headers.

## Integration Points

This interface is consumed by register-level VFE code, while VBIF resource mapping is performed by `msm_vfe_subdev_init()` in `camss-vfe.c` based on `struct vfe_subdev_resources`.

## Risks

The API exposes raw register offsets and values, so misuse can bypass hardware-specific validation. Callers must coordinate with resource metadata to avoid calling it for VFE instances that do not have VBIF.

## Test/Build Signals

Compile coverage is provided when VFE hardware files include the header and link against `camss-vfe-vbif.c`. Runtime validation is indirect: successful VFE probe and capture on VBIF-equipped SoCs without bus ordering or DMA errors.
