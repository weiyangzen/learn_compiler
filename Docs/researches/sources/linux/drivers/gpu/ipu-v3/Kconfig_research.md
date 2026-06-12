# Research: sources/linux/drivers/gpu/ipu-v3/Kconfig

## Purpose
This Kconfig fragment defines the `IMX_IPUV3_CORE` build option for the i.MX5/i.MX6 Image Processing Unit v3 core driver. It controls whether the shared IPUv3 support code and submodules can be built into the kernel or as a module.

## Important APIs/Data Structures
- `config IMX_IPUV3_CORE` is a tristate option named "IPUv3 core support".
- The option depends on `SOC_IMX5 || SOC_IMX6Q || COMPILE_TEST`.
- It includes a DRM consistency dependency, `depends on DRM || !DRM`, so a built-in IPU core is not selected when DRM itself is modular.
- It selects `BITREVERSE`, `GENERIC_IRQ_CHIP`, and `GENERIC_ALLOCATOR if DRM`.

## Control Flow
Kconfig exposes the option only for matching i.MX SoCs or compile-test builds. When selected, it pulls in helpers needed by the source files in this directory: bit reversal for rotation encoding, generic IRQ chip infrastructure for IPU interrupt domains, and the generic allocator when DRM-enabled PRE/PRG support needs IRAM allocation.

## Dependencies
The entry depends on SoC symbols or `COMPILE_TEST`, the DRM build state, and generic kernel infrastructure selected by this option. The help text states that this enables IPU base support, not a full display or capture pipeline by itself.

## Integration Points
`Makefile` consumes `CONFIG_IMX_IPUV3_CORE` to build `imx-ipu-v3.o`. Other drivers, especially DRM and V4L2 clients, depend on this core for exported IPU APIs such as channel allocation, CPMEM setup, CSI/DI/DC/DP configuration, IC processing, and image conversion.

## Risks
- The DRM dependency is subtle: if DRM is modular, this option cannot be built-in. Changing it can create unresolved symbol or link-order problems.
- `GENERIC_ALLOCATOR` is selected only under DRM, matching PRE/PRG use; enabling those files outside DRM would require revisiting this dependency.
- The option name says "core support", so downstream Kconfig users must still select or enable display/capture clients separately.

## Test/Build Signals
The key signal is successful Kconfig resolution and compilation of `imx-ipu-v3.o` under i.MX5, i.MX6Q, and `COMPILE_TEST`. Matrix checks should include `DRM=y`, `DRM=m`, and `DRM=n` to validate the dependency comment encoded in the file.
