# Research: sources/linux/include/linux/intel_th.h

## Purpose
Defines Intel Trace Hub MSU buffer registration interfaces for external buffer providers.

## Important APIs/Data Structures
`struct msu_buffer` describes buffer name, owner, callbacks, windows, and locking behavior. APIs register/unregister MSU buffers and unlock MSC windows; `module_intel_th_msu_buffer()` provides module boilerplate.

Structures: `struct msu_buffer`.
Representative macros/constants: `_INTEL_TH_H_`, `module_intel_th_msu_buffer`.
Representative prototypes/inlines: `void *(*assign)(struct device *dev, int *mode);`; `void (*unassign)(void *priv);`; `void (*free_window)(void *priv, struct sg_table *sgt);`; `void (*activate)(void *priv);`; `void (*deactivate)(void *priv);`; `int (*ready)(void *priv, struct sg_table *sgt, size_t bytes);`; `void intel_th_msu_buffer_unregister(const struct msu_buffer *mbuf);`; `void intel_th_msc_window_unlock(struct device *dev, struct sg_table *sgt);`; `module_exit(__buffer##_exit);`.

## Control Flow
A buffer provider registers an MSU buffer implementation; Intel TH uses callbacks to allocate/map/activate trace windows; unregister removes the provider.

## Dependencies
- Direct includes: `linux/scatterlist.h`.

## Integration Points
Connects Intel Trace Hub, scatter-gather trace buffers, devices, modules, and MSC window management.

## Risks
Trace buffer windows involve DMA/scatterlist lifetime. Callback implementations must synchronize with active tracing and module unload.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
