# Research: sources/linux/drivers/gpu/ipu-v3/ipu-vdi.c

## Purpose
This file implements IPU Video Deinterlacer support. It configures VDI frame size, input chroma mode, motion-processing mode, field order, FIFO watermarks/bursts, and module enable state for deinterlacing pipelines.

## Important APIs and Data Structures
`struct ipu_vdi` stores the VDI MMIO base, module enable mask, spinlock, use count, and parent IPU. Exported APIs are `ipu_vdi_get()`, `ipu_vdi_put()`, `ipu_vdi_set_field_order()`, `ipu_vdi_set_motion()`, `ipu_vdi_setup()`, `ipu_vdi_enable()`, and `ipu_vdi_disable()`. Hardware programming uses `VDI_FSIZE` and `VDI_C`, with masks for motion selection, chroma mode, burst sizes, watermark levels, and top-field control.

## Control Flow
Initialization allocates and maps the VDI block, initializes locking, stores the module mask, and attaches the private object to `ipu->vdi_priv`. `ipu_vdi_setup()` writes the frame dimensions and chooses 4:2:2 or 4:2:0 mode based on media bus code, then programs burst and watermark defaults. Field order and motion mode are updated independently by read-modify-write under the spinlock. Enable and disable reference-count access to the hardware module, enabling on transition from zero and disabling on transition back to zero.

## Dependencies
The file depends on kernel IO and spinlocks, public V4L2/media-bus constants, and private IPU module-gating APIs from `ipu-prv.h`. The parent IPU core supplies the MMIO base and `IPU_CONF_VDI_EN`-style module mask.

## Integration Points
VDI is used by IPU image-processing pipelines that deinterlace captured or memory-fed fields before further processing or display. The object is obtained from `ipu_vdi_get()` through `struct ipu_soc`, while setup parameters are driven by media formats and V4L2 field metadata.

## Risks
`ipu_vdi_setup()` ORs `pixel_fmt` into `VDI_C` without clearing the chroma bit first, so changing between 4:2:2 and 4:2:0 modes could preserve stale state. Frame dimensions are written as `xres - 1` and `yres - 1` without local validation. `ipu_vdi_get()` is a simple pointer return with no allocation/use tracking, so callers must coordinate ownership externally.

## Test/Build Signals
Useful signals are successful compilation with V4L2/media constants, clean VDI init under IPU probe, deinterlaced output with correct field order for NTSC/PAL and explicit V4L2 field settings, and balanced enable/disable counts during stream start/stop.
