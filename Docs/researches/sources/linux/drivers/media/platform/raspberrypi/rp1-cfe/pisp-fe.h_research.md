# Research: sources/linux/drivers/media/platform/raspberrypi/rp1-cfe/pisp-fe.h

## Purpose
This header declares the PiSP Front End subdevice state, pad indexes, and public helper APIs used by the main RP1 CFE driver.

## Important APIs/data structures
`enum pisp_fe_pads` defines the FE stream input, config input, two image outputs, stats output, and total pad count. `struct pisp_fe_device` stores the parent V4L2 device, MMIO base, hardware revision, input frame counter, media pads, and V4L2 subdev. Public functions cover ISR dispatch, config validation, job submission, hardware start/stop, and subdev init/uninit.

## Control flow
The header has no executable flow. `cfe.c` embeds a `struct pisp_fe_device`, initializes its parent/base fields, calls `pisp_fe_init()` at probe, then uses the declared helpers during buffer preparation, streaming, job scheduling, IRQ handling, and removal.

## Dependencies
It includes debugfs/MMIO/types, V4L2/media device and subdev headers, and PiSP FE config UAPI definitions. The job submission API uses `struct vb2_buffer` pointers through declarations from included media headers in the implementation context.

## Integration points
This is the local API boundary between CFE orchestration and FE hardware programming. It keeps FE register/config details in `pisp-fe.c` while allowing `cfe.c` to coordinate FE jobs with CSI2 DMA buffers.

## Risks
Pad index changes must be synchronized with `node_desc[]` link pads in `cfe.c`. The config-validation signature depends on output node formats; if FE outputs gain more nodes or planes, this interface will need expansion.

## Test/build signals
Successful compilation of `cfe.c` and `pisp-fe.c` validates the declarations. Runtime media graph inspection should show the pad layout matching this enum, and FE-routed streaming should exercise all helper calls.
