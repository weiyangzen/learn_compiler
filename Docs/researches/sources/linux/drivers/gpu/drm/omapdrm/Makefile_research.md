# Research: sources/linux/drivers/gpu/drm/omapdrm/Makefile

## Purpose
Declares the OMAP DRM object composition and conditional DSS/display-interface objects.

## Important APIs and Data Structures
- Build entries: `omapdrm-y := omap_drv.o \`, `omapdrm-$(CONFIG_DRM_FBDEV_EMULATION) += omap_fbdev.o`, `omapdrm-y += dss/base.o dss/output.o dss/dss.o dss/dispc.o \`, `omapdrm-$(CONFIG_OMAP2_DSS_DPI) += dss/dpi.o`, `omapdrm-$(CONFIG_OMAP2_DSS_VENC) += dss/venc.o`, `omapdrm-$(CONFIG_OMAP2_DSS_SDI) += dss/sdi.o`, `omapdrm-$(CONFIG_OMAP2_DSS_DSI) += dss/dsi.o`, `omapdrm-$(CONFIG_OMAP2_DSS_HDMI_COMMON) += dss/hdmi_common.o dss/hdmi_wp.o \`, `omapdrm-$(CONFIG_OMAP4_DSS_HDMI) += dss/hdmi4.o dss/hdmi4_core.o`, `omapdrm-$(CONFIG_OMAP4_DSS_HDMI_CEC) += dss/hdmi4_cec.o`, and 2 more.
- Data shape is declarative Kbuild syntax rather than runtime C/Rust structures.

## Control Flow
- The file is declarative: Kbuild evaluates the listed object assignments and conditional lines to choose which objects enter the driver build.
- Important build lines visible here are `omapdrm-y := omap_drv.o \`, `omapdrm-$(CONFIG_DRM_FBDEV_EMULATION) += omap_fbdev.o`, `omapdrm-y += dss/base.o dss/output.o dss/dss.o dss/dispc.o \`, `omapdrm-$(CONFIG_OMAP2_DSS_DPI) += dss/dpi.o`, `omapdrm-$(CONFIG_OMAP2_DSS_VENC) += dss/venc.o`, `omapdrm-$(CONFIG_OMAP2_DSS_SDI) += dss/sdi.o`, `omapdrm-$(CONFIG_OMAP2_DSS_DSI) += dss/dsi.o`, `omapdrm-$(CONFIG_OMAP2_DSS_HDMI_COMMON) += dss/hdmi_common.o dss/hdmi_wp.o \`, and 4 more.

## Dependencies
- Configuration symbols visible here: `CONFIG_DRM_FBDEV_EMULATION`, `CONFIG_OMAP2_DSS_DPI`, `CONFIG_OMAP2_DSS_VENC`, `CONFIG_OMAP2_DSS_SDI`, `CONFIG_OMAP2_DSS_DSI`, `CONFIG_OMAP2_DSS_HDMI_COMMON`, `CONFIG_OMAP4_DSS_HDMI`, `CONFIG_OMAP4_DSS_HDMI_CEC`, `CONFIG_OMAP5_DSS_HDMI`, `CONFIG_OMAP2_DSS_DEBUG`, and 1 more.
- Depends on DRM/OMAP display-subsystem device registration and OF graph/component helpers visible in this file.

## Integration Points
- Integrates with OMAP DRM and DSS display pipelines by connecting Kconfig/build selections to DSS device registration and OF topology discovery.
- Component-list helpers bridge device-tree graph endpoints into DRM component binding.

## Risks
- OMAP DSS registration relies on OF graph topology and list lifetime; missed unregister paths or endpoint mismatches can break component binding.
- Kconfig/build option changes can silently drop display-interface objects needed by specific boards.

## Test and Build Signals
- Build signal is that the expected objects are present in the compiled driver for the enabled configuration.
- Review signal is matching object names to the source files in this report set without introducing unrelated build coverage.
