# Research: sources/linux/drivers/remoteproc/Makefile

## Purpose
This Makefile maps remoteproc Kconfig symbols to the core framework objects and platform-specific remote processor drivers. It defines the composition of the `remoteproc.o` aggregate and the object files built for each enabled SoC driver.

## Important APIs and Data Structures
- `obj-$(CONFIG_REMOTEPROC) += remoteproc.o` builds the framework aggregate when the core is enabled.
- `remoteproc-y` lists the core implementation units: core, coredump, debugfs, sysfs, virtio, and ELF loader.
- `obj-$(CONFIG_REMOTEPROC_CDEV)` adds the optional character-device interface.
- Per-driver `obj-$(CONFIG_*)` lines map config symbols such as `DA8XX_REMOTEPROC` to objects such as `da8xx_remoteproc.o`.
- Composite targets such as `qcom_wcnss_pil-y` combine multiple source files into one module.

## Control Flow
Kbuild expands each `obj-$(CONFIG_...)` assignment according to whether the symbol is built-in, module, or disabled. The `remoteproc-y` list is linked into `remoteproc.o` when `CONFIG_REMOTEPROC=y`. For platform drivers, enabled symbols add their object files to the directory build; multi-object entries include shared support objects such as `ti_k3_common.o`.

## Dependencies
- All decisions are driven by the Kconfig symbols defined in `drivers/remoteproc/Kconfig`.
- Object names must correspond to source files in the same directory.
- Shared objects such as `qcom_common.o`, `qcom_q6v5.o`, and `ti_k3_common.o` depend on their Kconfig helper symbols or paired platform driver entries.

## Integration Points
- Remoteproc core source files are grouped into a single framework object consumed by all drivers.
- Platform objects such as `da8xx_remoteproc.o` are selected through their Kconfig symbols.
- Qualcomm WCNSS and TI K3 drivers demonstrate multi-file module composition.
- Adding a new remoteproc driver requires a matching Kconfig symbol and a Makefile object assignment here.

## Risks
- Shared files listed alongside multiple TI K3 drivers can be built into multiple modules unless Kconfig/module composition is kept consistent.
- Mismatches between Kconfig names and Makefile symbols silently omit drivers from builds.
- The core object list assumes ELF loading and virtio support are always part of `CONFIG_REMOTEPROC`; separating those features would require Makefile restructuring.
- Composite object naming must avoid collisions with direct `obj-*` targets.

## Test and Build Signals
- Build with `CONFIG_REMOTEPROC=y` should include `remoteproc_core.o`, coredump, debugfs, sysfs, virtio, and ELF loader in `remoteproc.o`.
- Build with `CONFIG_DA8XX_REMOTEPROC=m` should produce `da8xx_remoteproc.ko` when dependencies are met.
- `make M=drivers/remoteproc` under several configs should catch stale object names.
- Module builds for Qualcomm WCNSS and TI K3 drivers should verify composite object linkage.
