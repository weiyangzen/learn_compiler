# Research: sources/linux/drivers/misc/mei/Kconfig

## Purpose
This Kconfig file defines Intel Management Engine Interface core and transport/client driver options.

## Important APIs/Data Structures
The root symbol is `INTEL_MEI`, a tristate depending on PCI and `X86 || DRM_XE!=n || COMPILE_TEST`. Subsymbols include ME PCI transport, TXE, GSC, CSC, VSC hardware/MEI, Late Binding, and sourced HDCP/PXP/GSC proxy Kconfigs.

## Control Flow
There is no runtime flow. The option hierarchy gates which MEI buses, hardware transports, and client drivers are compiled.

## Dependencies
Dependencies reflect transport ownership: PCI for classic ME/CSC/TXE, DRM i915/xe integration for GSC and GSC proxy paths, ACPI/SPI/GPIOLIB for VSC, and `INTEL_MEI_ME` for features layered on the ME transport.

## Integration Points
The Makefile consumes these symbols to build `mei.o`, `mei-me.o`, `mei-gsc.o`, `mei-csc.o`, `mei-txe.o`, VSC modules, HDCP/PXP subdirectories, GSC proxy, and Late Binding support.

## Risks
Some symbols are compile-testable outside their normal platform, so runtime availability still depends on matching hardware and auxiliary/PCI devices. DRM dependency expressions prevent building GSC clients without a graphics provider unless compile testing.

## Test/Build Signals
Build outputs should match selected symbols. Runtime `/dev/mei*`, MEI bus devices, and auxiliary GSC devices appear only when corresponding transport drivers bind successfully.
