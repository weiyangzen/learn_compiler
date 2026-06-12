# Research: sources/linux/drivers/hwtracing/intel_th/Kconfig

## Purpose
This Kconfig file declares configuration options for the Intel Trace Hub controller, platform glue layers, subdevices, memory sink, PTI output, software trace integration, and debug support.

## Important APIs/Data Structures
The key symbols are `INTEL_TH`, `INTEL_TH_PCI`, `INTEL_TH_ACPI`, `INTEL_TH_GTH`, `INTEL_TH_STH`, `INTEL_TH_MSU`, `INTEL_TH_PTI`, and `INTEL_TH_DEBUG`. Dependencies include `HAS_DMA`, `HAS_IOMEM`, `PCI`, `ACPI`, `STM`, `MMU`, and `DEBUG_FS`.

## Control Flow
Kconfig selection starts with `INTEL_TH`; all suboptions are nested under `if INTEL_TH`. Enabling the controller permits optional PCI and ACPI glue, Global Trace Hub, Software Trace Hub, Memory Storage Unit, PTI output, and debug support. The selected symbols drive object inclusion through the Makefile.

## Dependencies
The controller requires DMA and MMIO support. PCI and ACPI glue require their respective subsystems. STH depends on the STM class, MSU depends on MMU, and debug support depends on debugfs.

## Integration Points
This file integrates the Intel TH driver family into the kernel configuration system and controls which objects from `drivers/hwtracing/intel_th` are built. Help text documents user-visible functionality and expected host-debugger behavior for ACPI devices.

## Risks
Incorrect dependencies could allow unsupported builds or hide valid hardware support. Because subdevices depend on `INTEL_TH`, enabling a sink without the bus/common controller is intentionally impossible. ACPI host-mode wording signals reduced target-side controls, which user-space tooling must expect.

## Test/Build Signals
Build signals include menuconfig visibility under hardware tracing, successful allmodconfig coverage, and correct object inclusion when each symbol is toggled. Runtime signals depend on selected glue layer and subdevice drivers binding to PCI, ACPI, GTH, STH, MSU, or PTI hardware.
