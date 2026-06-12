# Research: sources/linux/drivers/remoteproc/Kconfig

## Purpose
This file defines the Kconfig menu for the Linux remoteproc subsystem and its platform drivers. It controls whether the core remote processor framework, optional userspace character-device interface, and SoC-specific remoteproc drivers are built.

## Important APIs and Data Structures
- `menu "Remoteproc drivers"` scopes all remoteproc configuration symbols.
- `config REMOTEPROC` is the primary framework switch and selects core dependencies such as firmware loading, virtio, CRC32, and device coredumps.
- Driver symbols such as `DA8XX_REMOTEPROC`, `OMAP_REMOTEPROC`, `QCOM_Q6V5_*`, `TI_K3_*_REMOTEPROC`, and `XLNX_R5_REMOTEPROC` expose SoC-specific support.
- Helper symbols such as `QCOM_PIL_INFO`, `QCOM_RPROC_COMMON`, and `QCOM_Q6V5_COMMON` are selected by user-facing Qualcomm drivers.
- The `if REMOTEPROC` block gates all child options on the core framework.

## Control Flow
Kconfig evaluation first decides whether `REMOTEPROC` can be enabled, requiring `HAS_DMA`. When enabled, child driver prompts become visible if their architecture, mailbox, firmware, rpmsg, trustzone, or compile-test dependencies are satisfied. Selecting a platform driver may select helper libraries, mailbox support, firmware loaders, or common remoteproc components.

The DA8xx option specifically depends on `ARCH_DAVINCI_DA8XX` and `DMA_CMA`, describes the firmware filename module parameter, and defaults the firmware name to `rproc-dsp-fw` when the driver does not receive one.

## Dependencies
- Global framework dependencies include DMA support, firmware loader, virtio, CRC32, and coredump support.
- Platform drivers depend on their SoC architecture symbols and often mailbox, rpmsg, syscon, SCM, TI SCI, or firmware-loader support.
- Some options allow `COMPILE_TEST` to broaden build coverage outside the target architecture.
- Qualcomm options use dependency expressions to avoid forcing optional RPMSG/SYSMON/AOSS providers when they are disabled.

## Integration Points
- `Makefile` consumes these symbols to compile the matching objects.
- Firmware-loading behavior described here is implemented in drivers such as `da8xx_remoteproc.c`.
- Remoteproc core features exposed by sysfs, debugfs, cdev, virtio, coredump, and ELF loader are enabled through the top-level and child symbols.
- Architecture maintainers add SoC drivers by introducing a config symbol here and a matching Makefile object.

## Risks
- Dependency expressions can hide drivers unexpectedly when optional providers are enabled as incompatible link types.
- `REMOTEPROC` is a `bool`, so the core framework is built-in when enabled while many drivers are `tristate`; link and init ordering must match that model.
- Help text mentions platform firmware expectations, but Kconfig cannot validate firmware presence.
- Compile-test coverage varies across drivers, leaving some platform-only code harder to build-test generically.

## Test and Build Signals
- `make menuconfig` or `scripts/kconfig` checks should verify prompts appear only under the intended architectures/dependencies.
- Build tests should cover `REMOTEPROC=y`, `REMOTEPROC_CDEV=y`, key SoC drivers as modules, and compile-test-enabled drivers.
- DA8xx configuration should confirm `DMA_CMA` and `ARCH_DAVINCI_DA8XX` gate object inclusion.
- Qualcomm and TI K3 symbols should be tested with optional RPMSG/SYSMON/TI SCI providers enabled, disabled, and module-built where applicable.
