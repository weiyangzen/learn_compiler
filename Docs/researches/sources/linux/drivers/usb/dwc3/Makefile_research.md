# Research: sources/linux/drivers/usb/dwc3/Makefile

## Purpose

`Makefile` defines how the Linux build system composes the DWC3 USB3 driver. It builds the core `dwc3.o` aggregate, conditionally adds host, gadget, dual-role, ULPI, tracing, and debugfs objects, and maps platform glue Kconfig symbols to their corresponding object files.

The file is the build counterpart to `Kconfig`; it translates selected configuration symbols into compilation units.

## Important APIs and Data Structures

This file contains kbuild variables rather than C APIs:

- `obj-$(CONFIG_USB_DWC3) += dwc3.o` builds the aggregate DWC3 core object.
- `dwc3-y := core.o` makes `core.o` the base object.
- Conditional additions append `trace.o`, `host.o`, `gadget.o`, `ep0.o`, `drd.o`, `ulpi.o`, and `debugfs.o` based on tracing, mode, ULPI, and debugfs symbols.
- Glue object mappings include `dwc3-am62.o`, `dwc3-apple.o`, `dwc3-omap.o`, `dwc3-exynos.o`, `dwc3-pci.o`, `dwc3-haps.o`, `dwc3-keystone.o`, `dwc3-meson-g12a.o`, `dwc3-of-simple.o`, `dwc3-st.o`, `dwc3-qcom.o`, `dwc3-qcom-legacy.o`, `dwc3-imx8mp.o`, `dwc3-imx.o`, `dwc3-xilinx.o`, `dwc3-octeon.o`, `dwc3-rtk.o`, `dwc3-generic-plat.o`, and `dwc3-google.o`.
- `CFLAGS_trace.o := -I$(src)` ensures trace generation can locate its header.

## Control Flow

Kbuild first includes `dwc3.o` when `CONFIG_USB_DWC3` is enabled. It always links `core.o` into that aggregate. It conditionally appends trace support when tracing is configured, host support when host or dual-role mode is selected, gadget and endpoint-zero support when gadget or dual-role mode is selected, DRD support for dual-role mode, ULPI support when configured, and debugfs support when debugfs is enabled.

After the aggregate core section, platform-specific glue objects are added independently according to their Kconfig symbols. Qualcomm selects both `dwc3-qcom.o` and `dwc3-qcom-legacy.o` from `CONFIG_USB_DWC3_QCOM`.

## Dependencies

This Makefile depends on Kconfig symbols defined in `sources/linux/drivers/usb/dwc3/Kconfig` and broader kernel symbols such as `CONFIG_TRACING` and `CONFIG_DEBUG_FS`. It assumes all named source files exist in the DWC3 directory and that conditional symbols provide the required subsystem headers and exported symbols.

The trace object requires include path adjustment because `define_trace.h` must locate the local trace header.

## Integration Points

The file integrates DWC3 into the kernel build through the standard `obj-*` and aggregate-object `*-y` kbuild patterns. Core composition must stay synchronized with mode-selection semantics in Kconfig: host mode needs `host.o`, gadget mode needs `gadget.o` and `ep0.o`, and dual-role mode needs both plus `drd.o`.

Glue mappings must stay synchronized with Kconfig platform symbols and actual source filenames. The Makefile comment explicitly requires glue layers to avoid architecture-specific build assumptions so broad kernel configs keep compiling.

## Risks

- If Kconfig exposes a symbol without a matching object mapping, the selected driver will not build. If the Makefile references a missing object, builds fail immediately.
- Conditional `ifneq ($(CONFIG_USB_DWC3_DUAL_ROLE),)` treats any non-empty value as enabled, including module-like values if they occurred for that symbol. For current boolean mode symbols this is expected.
- Qualcomm builds both current and legacy glue from one symbol, increasing the chance of duplicate binding or dependency surprises if their internal match tables overlap.
- Debugfs and tracing are broad build-time options; adding those objects can reveal missing prototypes or include path assumptions not seen in minimal builds.

## Test and Build Signals

Primary validation is kbuild across DWC3 host-only, gadget-only, dual-role, tracing, debugfs, ULPI, and platform glue combinations. `allmodconfig` and `allyesconfig` are especially valuable because the Makefile is designed to keep all glue layers buildable across architectures.

Expected build products include `dwc3.o` when `USB_DWC3` is enabled and per-platform modules or built-ins when their glue symbols are selected. A mismatch between `Kconfig` symbols and `obj-*` lines is the main failure mode this file can introduce.
