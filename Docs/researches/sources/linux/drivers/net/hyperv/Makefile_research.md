# Research: sources/linux/drivers/net/hyperv/Makefile

## Purpose
This Makefile wires the Hyper-V network driver configuration symbol to the composite kernel object that implements the driver.

## Important APIs/data structures
- `obj-$(CONFIG_HYPERV_NET) += hv_netvsc.o` registers `hv_netvsc.o` as the build target when `CONFIG_HYPERV_NET` is enabled.
- `hv_netvsc-y := netvsc_drv.o netvsc.o rndis_filter.o netvsc_trace.o netvsc_bpf.o` defines the component object list that is linked into the composite driver object.

## Control flow
Kernel kbuild evaluates `CONFIG_HYPERV_NET`. If enabled, kbuild compiles the listed component C files into object files and links them into `hv_netvsc.o`. The resulting object is either built into the kernel image or emitted as a module depending on whether the config symbol is `y` or `m`.

## Dependencies
The Makefile depends on the Kconfig symbol from `Kconfig`. Its component list depends on local implementation files: the front-end netdev driver, the netvsc VMBus core, RNDIS filter, trace definitions, and BPF/XDP helper implementation.

## Integration points
This file is the build integration point between `CONFIG_HYPERV_NET` and the Hyper-V netvsc source set. The inclusion of `netvsc_bpf.o` means BPF/XDP support is compiled as part of the driver object rather than as a separate optional submodule in this directory.

## Risks
Any source file added to the Hyper-V driver stack must be added to `hv_netvsc-y` or it will not link into the driver. Conversely, removing or renaming a listed source without updating this Makefile will break builds. Since all listed objects are unconditional under `CONFIG_HYPERV_NET`, code-level conditional compilation must handle feature-specific dependencies.

## Test/build signals
The main signal is a successful kernel build with `CONFIG_HYPERV_NET=y` or `m` producing `hv_netvsc.o` from all five listed component objects. Dependency or symbol failures will usually show up at compile or final link time.
