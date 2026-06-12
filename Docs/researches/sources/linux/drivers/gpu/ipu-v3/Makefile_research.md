# Research: sources/linux/drivers/gpu/ipu-v3/Makefile

## Purpose
This Makefile assembles the IPUv3 core driver object. It lists the common IPU submodule sources and conditionally includes DRM-only PRE/PRG support.

## Important APIs/Data Structures
- `obj-$(CONFIG_IMX_IPUV3_CORE) += imx-ipu-v3.o` builds the aggregate object when the Kconfig option is enabled.
- `imx-ipu-v3-objs` includes `ipu-common.o`, `ipu-cpmem.o`, `ipu-csi.o`, `ipu-dc.o`, `ipu-di.o`, `ipu-dp.o`, `ipu-dmfc.o`, `ipu-ic.o`, `ipu-ic-csc.o`, `ipu-image-convert.o`, `ipu-smfc.o`, and `ipu-vdi.o`.
- Under `ifdef CONFIG_DRM`, `ipu-pre.o` and `ipu-prg.o` are appended.

## Control Flow
The Makefile has a single aggregate build path. Enabling `CONFIG_IMX_IPUV3_CORE` causes Kbuild to compile the listed object files and link them into `imx-ipu-v3.o`. If DRM is present in the build configuration, the prefetch and PRG helpers are included in the same module/object so the common probe path can register their platform drivers.

## Dependencies
The file depends on the `IMX_IPUV3_CORE` Kconfig symbol and the `CONFIG_DRM` preprocessor/build symbol. It assumes the rest of the IPUv3 directory provides `ipu-smfc.o` and `ipu-vdi.o` even though they are outside this work item.

## Integration Points
`ipu-common.c` references `ipu_pre_drv` and `ipu_prg_drv` only under `IS_ENABLED(CONFIG_DRM)`, matching this Makefile's conditional inclusion. The aggregate object exports symbols used by DRM/V4L2 clients through the kernel symbol table.

## Risks
- Removing or moving objects from the aggregate can break exported symbol availability for client drivers.
- The DRM conditional must remain aligned with `ipu-common.c`; otherwise driver registration arrays could reference missing objects or omit available platform drivers.
- `ipu-image-convert.o` is always included, so its dependencies must remain satisfiable even when DRM is off.

## Test/Build Signals
Build signals are successful Kbuild compilation for `CONFIG_IMX_IPUV3_CORE=y` and `=m`, with and without `CONFIG_DRM`. A useful sanity check is that `ipu-pre.o` and `ipu-prg.o` appear only in DRM-enabled builds.
