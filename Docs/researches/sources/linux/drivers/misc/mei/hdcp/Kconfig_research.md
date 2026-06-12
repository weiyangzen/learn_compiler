# Research: sources/linux/drivers/misc/mei/hdcp/Kconfig

## Purpose
This Kconfig fragment declares the `INTEL_MEI_HDCP` option for the MEI HDCP client driver. It controls whether the MEI-to-i915 HDCP 2.2 translation driver is built.

## Important APIs/Data Structures
The only configuration symbol is `INTEL_MEI_HDCP`, a tristate named "Intel HDCP2.2 services of ME Interface". It depends on `INTEL_MEI_ME`, `DRM_I915`, and `X86`, and it selects `INTEL_MEI_ME`. The help text states that the driver enables Intel HDCP 2.2 services through the ME interface.

## Control Flow
Kconfig has no runtime control flow. At configuration time, enabling this symbol allows the build to compile the `mei_hdcp` module or link it built-in, subject to its dependencies.

## Dependencies
The declared dependencies tie the driver to x86, the MEI PCI/ME transport, and the i915 DRM driver. The `select INTEL_MEI_ME` line ensures the ME transport is available when the HDCP client is enabled.

## Integration Points
The symbol is consumed by the HDCP `Makefile`, which adds `mei_hdcp.o` to the build as `obj-$(CONFIG_INTEL_MEI_HDCP)`. At runtime, `mei_hdcp.c` binds to the MEI HDCP firmware UUID and registers as an i915 HDCP component master.

## Risks
Because the driver depends on both MEI and i915, mismatched Kconfig settings can hide the driver or pull in more MEI support than expected. The `select INTEL_MEI_ME` relationship should be checked if MEI transport dependencies change.

## Test/Build Signals
Configuration tests should verify that `CONFIG_INTEL_MEI_HDCP=m` builds a module and that built-in configurations link when `DRM_I915` and `INTEL_MEI_ME` are available. The absence of unresolved i915 component or MEI client symbols is the main build signal.
