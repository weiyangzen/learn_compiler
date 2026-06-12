# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/core/subdev.h

## Purpose
This NVKM core header defines the shared contract for NVKM subdevice base class, lifecycle, interrupt hook, and logging macros. It is part of the low-level Nouveau kernel object model and exposes the structs, callback tables, helper macros, and constructor/destructor prototypes used by concrete GPU-family implementations.

## Important APIs/Data Structures
- Data structures: `nvkm_subdev`, `nvkm_subdev_func`, `nvkm_device`, `mutex`, `nvkm_inth`, `list_head`.
- Enums: `nvkm_subdev_type`, `nvkm_suspend_state`.
- Functions/prototypes: `nvkm_subdev_new_`, `__nvkm_subdev_ctor`, `nvkm_subdev_ctor`, `nvkm_subdev_disable`, `nvkm_subdev_del`, `nvkm_subdev_ref`, `nvkm_subdev_unref`, `nvkm_subdev_preinit`, `nvkm_subdev_oneinit`, `nvkm_subdev_init`, `nvkm_subdev_fini`, `nvkm_subdev_info`, `nvkm_subdev_intr`.
- Macros/constants: `__NVKM_SUBDEV_H__`, `NVKM_LAYOUT_ONCE`, `NVKM_LAYOUT_INST`, `nvkm_printk_ok`, `nvkm_printk___`, `nvkm_printk__`, `nvkm_printk_`, `nvkm_printk`, `nvkm_fatal`, `nvkm_error`, `nvkm_warn`, `nvkm_info`, `nvkm_debug`, `nvkm_trace`, `nvkm_spam`, `nvkm_error_ratelimited`.

## Control Flow
The header defines lifecycle and dispatch shape rather than implementing it. Callers construct the object, bind a function table, then use the exported helpers/macros to route init/fini, mapping, allocation, lookup, logging, or access operations through that table. The control flow is therefore indirect and depends on the concrete NVKM implementation selected for the GPU.

## Dependencies
- Includes: `<core/device.h>`, `<core/layout.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated across NVKM engines, subdevices, and memory-management code. Concrete GPU-family modules include this header to share NVKM subdevice base class, lifecycle, interrupt hook, and logging macros semantics while keeping implementation-specific function tables elsewhere.

## Risks
This header participates in shared NVKM infrastructure, so callback-table or lifetime changes have broad blast radius. The main risks are reference-count imbalance, missing optional callback checks, lock/order assumptions hidden behind helper macros, and inconsistent semantics across GPU-family implementations of NVKM subdevice base class, lifecycle, interrupt hook, and logging macros.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nvkm_subdev_new_` must match their implementations and device-selection tables. Runtime validation comes indirectly through NVKM object/subdevice/device initialization and teardown paths.
