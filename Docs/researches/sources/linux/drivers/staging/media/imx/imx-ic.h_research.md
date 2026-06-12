# Research: sources/linux/drivers/staging/media/imx/imx-ic.h

## Purpose
`imx-ic.h` defines the private interface between the i.MX media IC common registration code and individual Image Converter task implementations.

## Important APIs/data structures
- `struct imx_ic_priv` carries common state: IPU device, IPU handle, embedded V4L2 subdev, task ID, and task-private pointer.
- `struct imx_ic_ops` provides task-specific subdev ops, internal ops, entity ops, init callback, and remove callback.
- `imx_ic_prp_ops` and `imx_ic_prpencvf_ops` are extern operation tables implemented by PRP and PRPENC/VF files.

## Control flow
`imx-ic-common.c` allocates `imx_ic_priv`, selects an `imx_ic_ops` table, initializes the embedded subdev/entity from the table, then calls task-specific `init()`. On unregister, it calls the matching `remove()`.

## Dependencies
The header depends on V4L2 subdev types and the i.MX IPU types referenced through pointers. Implementations include this header alongside `imx-media.h`.

## Integration points
This is the contract shared by `imx-ic-common.c`, `imx-ic-prp.c`, and `imx-ic-prpencvf.c`. It lets the common code remain generic while task files own pad layout, link behavior, controls, and streaming.

## Risks
The `task_priv` pointer is untyped and must match the selected ops table. Any new IC task must provide complete operation tables and lifecycle callbacks. Since the embedded `v4l2_subdev` is part of `imx_ic_priv`, lifetime is tied to the device-managed allocation done by the common registrar.

## Test/build signals
Compile-time validation confirms operation table declarations and structure users agree. Runtime validation is successful IC subdevice registration and task-specific private state retrieval through `v4l2_get_subdevdata()`.
