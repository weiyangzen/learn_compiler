# Research: sources/linux/drivers/misc/mei/hdcp/Makefile

## Purpose
This Makefile builds the MEI HDCP client driver object when `CONFIG_INTEL_MEI_HDCP` is enabled.

## Important APIs/Data Structures
The only build rule is `obj-$(CONFIG_INTEL_MEI_HDCP) += mei_hdcp.o`. There are no source-level APIs or data structures in this file.

## Control Flow
At kernel build time, Kbuild evaluates `CONFIG_INTEL_MEI_HDCP`. If the symbol is built-in, `mei_hdcp.o` is linked into the kernel; if it is modular, `mei_hdcp.ko` is produced; if disabled, the file is omitted.

## Dependencies
The dependency policy is declared in the adjacent `Kconfig`; this Makefile assumes those dependencies have already selected a valid build graph. `mei_hdcp.o` itself depends on MEI client-bus, component framework, DRM connector, and i915 HDCP interface headers through `mei_hdcp.c`.

## Integration Points
The Makefile integrates the HDCP client under the MEI misc driver subtree. It is the final bridge from the Kconfig symbol to compiling `mei_hdcp.c`.

## Risks
The rule is intentionally narrow. If future HDCP code is split into multiple source files, this Makefile must change to use a composite object list or additional `obj-*` entries. Otherwise new code will compile only if directly included, which would be undesirable.

## Test/Build Signals
`CONFIG_INTEL_MEI_HDCP=y` should include `mei_hdcp.o` in the built-in object list, and `CONFIG_INTEL_MEI_HDCP=m` should produce a loadable module. Build failures would generally indicate missing dependencies from Kconfig or changed symbol names in `mei_hdcp.c`.
