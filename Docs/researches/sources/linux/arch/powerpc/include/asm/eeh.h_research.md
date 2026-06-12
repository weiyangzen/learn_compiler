# Research: sources/linux/arch/powerpc/include/asm/eeh.h

## Purpose
Defines the core data model, state bits, callbacks, and MMIO-safe accessor layer for PowerPC EEH PCI error detection and recovery.

## Important APIs/data structures
Central structures are `struct eeh_pe`, `struct eeh_dev`, and `struct eeh_ops`. The header defines subsystem flags, PE/device state bits, reset and state enums, helper macros like `eeh_pe_for_each_dev`, accessors such as `eeh_dev_to_pe()`, serialization helpers, configuration/recovery hooks, and `eeh_read*()`/`eeh_memcpy_fromio()` wrappers for PPC64. It also provides stubbed no-op versions when `CONFIG_EEH` is off.

## Control flow
Platform code registers `eeh_ops`. Detection paths mark PEs and devices, queue or handle events, serialize confirmation with `confirm_error_lock`, inspect or reset PE state through `eeh_ops`, and use the MMIO wrappers to turn all-ones reads into recoverable EEH failures when enabled. Stubs collapse the subsystem to inert behavior when the config is disabled.

## Dependencies
Depends on `linux/init.h`, `linux/list.h`, `linux/string.h`, `linux/time.h`, `linux/atomic.h`, and `uapi/asm/eeh.h`, plus various PCI types from includers.

## Integration points
This header is the contract for pSeries/PowerPC PCI hotplug, IOMMU group association, MMIO access wrappers, and asynchronous EEH recovery flows.

## Risks
EEH sits on failure handling for live PCI fabrics, so state tracking errors can wedge devices or mis-handle false positives. The large set of stubs also means behavior diverges sharply across configs.

## Test/build signals
Build signals are successful compilation of EEH-enabled and EEH-disabled kernels. Runtime confidence comes from injected PCI errors, recovery events, and stable MMIO error detection on supported platforms.
