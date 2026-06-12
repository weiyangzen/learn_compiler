# Research: sources/linux/drivers/media/pci/intel/ipu3/Kconfig

## Purpose
This Kconfig entry controls the Intel IPU3 CIO2 CSI-2 receiver driver.

## Important APIs/Data Structures
It defines `CONFIG_VIDEO_IPU3_CIO2` as a tristate "Intel ipu3-cio2 driver". It depends on V4L2 video core, PCI, X86, ACPI or compile test, and has a compatibility dependency on `IPU_BRIDGE || !IPU_BRIDGE`.

## Control Flow
Selecting the option pulls in media-controller support, the V4L2 subdevice API, V4L2 fwnode support, and scatter-gather videobuf2 DMA support. The help text documents Skylake/Kaby Lake CSI-2 capture use and module name `ipu3-cio2`.

## Dependencies
The dependencies match the hardware and driver model: PCI IPU3 CIO2 on x86 platforms, ACPI-described sensors, fwnode graph parsing, media controller topology, and VB2 DMA-SG buffers.

## Integration Points
The `ipu3/Makefile` builds `ipu3-cio2.o` from this symbol. The driver can use IPU bridge support when available.

## Risks
The bridge dependency expression allows building with or without bridge support but requires consumers to handle both cases. Compile-test coverage is allowed without ACPI only when `COMPILE_TEST` is set.

## Test/Build Signals
Kconfig selection plus successful `ipu3-cio2` build validates dependencies. Runtime validation needs IPU3 hardware, camera sensor graph creation, and V4L2 capture operation.
