# Research: sources/linux/drivers/media/platform/synopsys/hdmirx/Makefile

## Purpose
This Makefile describes how the Synopsys HDMI RX driver object is built.

## Important APIs/Data Structures
The composite object `synopsys-hdmirx-objs` consists of `snps_hdmirx.o` and `snps_hdmirx_cec.o`. The Kbuild line `obj-$(CONFIG_VIDEO_SYNOPSYS_HDMIRX) += synopsys-hdmirx.o` connects the composite object to the Kconfig symbol.

## Control Flow
When `CONFIG_VIDEO_SYNOPSYS_HDMIRX` is enabled as built-in or module, Kbuild compiles both the main HDMI receiver implementation and the CEC companion implementation, then links them into one driver object.

## Dependencies
This file depends on the Kconfig symbol defined in the same directory. It assumes `snps_hdmirx.c` provides the platform driver entry point and `snps_hdmirx_cec.c` provides the CEC registration helpers referenced by the main file.

## Integration Points
The composite object lets the main HDMI RX driver call `snps_hdmirx_cec_register()` and `snps_hdmirx_cec_unregister()` without exposing a separate module boundary. It is integrated into the parent Synopsys platform media build through the directory-level source inclusion.

## Risks
Any missing symbol between the main and CEC objects will fail at link time. The module naming differs slightly between Kbuild object spelling (`synopsys-hdmirx`) and the Kconfig help text (`synopsys_hdmirx`), which is conventional for module filename conversion but worth confirming in packaging scripts.

## Test/Build Signals
A successful build should produce one HDMI RX object or module containing both capture and CEC code. Compile testing with `CONFIG_VIDEO_SYNOPSYS_HDMIRX=m` is the direct signal for this file.
