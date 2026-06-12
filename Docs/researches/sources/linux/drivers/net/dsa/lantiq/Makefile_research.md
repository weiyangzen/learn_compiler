# Research: sources/linux/drivers/net/dsa/lantiq/Makefile

## Purpose
This Makefile maps the Lantiq/MaxLinear DSA Kconfig symbols to the objects built for the kernel.

## Important APIs/Data Structures
- `obj-$(CONFIG_NET_DSA_LANTIQ_GSWIP) += lantiq_gswip.o` builds the platform/MMIO SoC wrapper.
- `obj-$(CONFIG_NET_DSA_LANTIQ_COMMON) += lantiq_gswip_common.o` builds the shared DSA implementation.
- `obj-$(CONFIG_NET_DSA_MXL_GSW1XX) += mxl-gsw1xx.o` builds the standalone MDIO GSW1xx wrapper.

## Control Flow
There is no runtime control flow. The file participates only in build-time object selection.

## Dependencies
It depends on Kconfig to select `NET_DSA_LANTIQ_COMMON` whenever either hardware driver is enabled. Object ordering is simple and has no composite object list.

## Integration Points
This file is the build bridge between `drivers/net/dsa/lantiq/Kconfig` and the source files that implement common GSWIP behavior and hardware-specific front ends.

## Risks
If a front-end driver is enabled without the common symbol, references to `gswip_probe_common()` and common DSA helpers would fail at link time. If new source files are added for the family, this Makefile must be updated to include them under the right symbols.

## Test/Build Signals
Build signals are visible in object selection: enabling the SoC driver should include `lantiq_gswip.o` and `lantiq_gswip_common.o`; enabling GSW1xx should include `mxl-gsw1xx.o` and `lantiq_gswip_common.o`.
