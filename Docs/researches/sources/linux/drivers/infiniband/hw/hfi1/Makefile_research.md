# Research: sources/linux/drivers/infiniband/hw/hfi1/Makefile

## Purpose

`Makefile` defines how the HFI1 driver module is assembled by the kernel build system. It maps `CONFIG_INFINIBAND_HFI1` to `hfi1.o`, lists all component object files included in the driver, conditionally adds debugfs/fault-injection objects, and sets per-file compiler flags.

## Important APIs and Data Structures

- `obj-$(CONFIG_INFINIBAND_HFI1) += hfi1.o` is the primary build-system entry.
- `hfi1-y` enumerates the object files linked into `hfi1.o`, including the listed `affinity.o` and `aspm.o`.
- Conditional additions include `debugfs.o` under `CONFIG_DEBUG_FS` and `fault.o` when both `CONFIG_FAULT_INJECTION` and `CONFIG_FAULT_INJECTION_DEBUG_FS` are enabled.
- `CFLAGS_trace.o = -I$(src)` adds a local include path for trace compilation.
- `CFLAGS_driver.o = -DHFI_DRIVER_VERSION_BASE=\"$(MVERSION)\"` injects a version string when `MVERSION` is supplied.

## Control Flow

Kernel kbuild evaluates `CONFIG_INFINIBAND_HFI1` to decide whether to build the module. The complete `hfi1-y` list determines link participation for core driver functions such as chip setup, device lifecycle, interrupts, SDMA, verbs, user interfaces, TID RDMA, netdev support, and platform helpers.

Debugfs and fault-injection objects are appended only when their configuration symbols are set. Per-object CFLAGS alter compilation for trace and driver version handling without changing the object list.

## Dependencies

The Makefile depends on Kconfig symbols from this directory and generic kernel debug/fault-injection symbols. It assumes all listed `.c` files exist in the same source directory and that trace compilation needs the local source directory in its include path.

## Integration Points

This file is the build integration point between `Kconfig` and the HFI1 C implementation. The listed `affinity.o` and `aspm.o` correspond to the affinity and ASPM source/header pairs in this work item. Optional `debugfs.o` and `fault.o` integrate diagnostics when enabled.

## Risks

- Removing an object from `hfi1-y` can produce link failures or silently drop driver functionality.
- Adding source files without updating this list leaves code unbuilt.
- Conditional debug/fault objects need matching `#ifdef` expectations in source; otherwise some configurations can fail while default builds pass.
- Per-file CFLAGS are easy to overlook during refactors, especially trace include path requirements.

## Test and Build Signals

- Build with `CONFIG_INFINIBAND_HFI1=m` should produce `hfi1.ko` from all `hfi1-y` objects.
- Build matrix coverage should include default, `CONFIG_DEBUG_FS=y`, and fault-injection debugfs configurations.
- A build using `MVERSION=<value>` should confirm `driver.o` receives `HFI_DRIVER_VERSION_BASE`.
