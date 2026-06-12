# Research: sources/linux/arch/powerpc/platforms/pseries/Kconfig

## Purpose
This file defines the configuration surface for the powerpc `pseries` platform. It enables the core pSeries machine target and gates optional subsystems such as shared-processor support, dispatch trace logging, collaborative memory management, EEH-adjacent infrastructure, eBus, secure virtualization, and storage-class memory.

## Important APIs/data structures
The file is declarative rather than code-bearing. The important interfaces are the `config` symbols themselves: `PPC_PSERIES`, `PPC_SPLPAR`, `DTL`, `IO_EVENT_IRQ`, `CMM`, `HTMDUMP`, `IBMEBUS`, `PAPR_SCM`, and `PPC_SVM`. Their `select`, `depends on`, and `default` relationships define which runtime code paths can even be built.

## Control flow
Kconfig evaluation starts with `PPC_PSERIES`, which selects a large block of generic powerpc and RTAS infrastructure and defaults to `y` on supported `PPC64`/`PPC_BOOK3S` builds. Optional features then layer on top of that base: `PPC_SPLPAR` enables shared-processor optimizations, `DTL` depends on `DEBUG_FS`, `CMM` depends on `PPC_SMLPAR`, `HTMDUMP` defaults to module form, and `PPC_SVM` selects the architecture hooks needed for confidential-computing support.

## Dependencies
Dependencies are primarily architectural and subsystem-level: RTAS, MSI, XICS/XIVE interrupt controllers, hotplug CPU and memory support, `DEBUG_FS`, `LIBNVDIMM`, `PERF_EVENTS`, KVM HV mode, and secure-boot or mem-encryption framework symbols.

## Integration points
The symbols in this file control compilation of the peer source files in the same directory and influence generic powerpc code through selected features like `PPC_RTAS`, `PPC_DOORBELL`, `ARCH_HAS_CC_PLATFORM`, and `ARCH_HAS_MEM_ENCRYPT`.

## Risks
Because many options default to `y`, disabled functionality often requires explicit opt-out. Several symbols expose deep platform behavior with small user-facing descriptions, so misconfiguration can remove important runtime services such as IO event IRQs, DLPAR-related support, or secure-guest hooks. The file also couples feature availability closely to other architecture symbols, which can produce non-obvious menu behavior.

## Test/build signals
The main build signals are whether the corresponding objects appear from `Makefile` conditionals and whether initcalls from those objects run at boot. `make menuconfig` visibility, `CONFIG_*` expansion in `.config`, and resulting object inclusion are the direct validation mechanisms for this file.
