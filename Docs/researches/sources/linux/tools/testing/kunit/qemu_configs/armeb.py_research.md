# Research: sources/linux/tools/testing/kunit/qemu_configs/armeb.py

## Purpose
Provides a big-endian ARM QEMU profile so KUnit can exercise ARM code paths with `CONFIG_CPU_BIG_ENDIAN=y`.

## Important APIs/data structures
Exports `QEMU_ARCH` with `linux_arch='arm'`, `qemu_arch='arm'`, `kernel_path='arch/arm/boot/zImage'`, `kernel_command_line='console=ttyAMA0'`, `extra_qemu_params=['-machine', 'virt']`, and Kconfig for big-endian CPU mode plus ARM virt and AMBA serial support.

## Control flow
The file is imported by `kunit_kernel`; no functions run after the dataclass is constructed. The Kconfig fragment is merged before olddefconfig and the QEMU fields drive the boot command.

## Dependencies
Depends on `QemuArchParams`, a big-endian-capable ARM kernel/toolchain, and QEMU ARM virt support.

## Integration points
Selected by `--arch=armeb` through the filename-to-architecture mapping in `kunit_kernel._default_qemu_config_path()`, while still building with `ARCH=arm`.

## Risks
The architecture name differs from `linux_arch`, so scripts or users may confuse `armeb` with a kernel `ARCH` value. Big-endian support can expose missing compiler or Kconfig dependencies.

## Test/build signals
`kunit.py run --arch=armeb` should build `ARCH=arm` with `CONFIG_CPU_BIG_ENDIAN=y` and emit KTAP over `ttyAMA0`.
