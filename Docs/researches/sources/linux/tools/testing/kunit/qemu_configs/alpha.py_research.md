# Research: sources/linux/tools/testing/kunit/qemu_configs/alpha.py

## Purpose
Defines the built-in KUnit QEMU profile for Alpha. It lets `kunit.py --arch=alpha` build an Alpha kernel and boot it under `qemu-system-alpha`.

## Important APIs/data structures
Exports `QEMU_ARCH`, a `QemuArchParams` instance with `linux_arch='alpha'`, `qemu_arch='alpha'`, `kernel_path='arch/alpha/boot/vmlinux'`, and `kernel_command_line='console=ttyS0'`. Its Kconfig fragment enables `CONFIG_SERIAL_8250` and `CONFIG_SERIAL_8250_CONSOLE`.

## Control flow
There is no runtime logic beyond module import. `kunit_kernel._get_qemu_ops()` imports this file, reads `QEMU_ARCH`, merges its Kconfig into the requested KUnit config, and later constructs a QEMU command from the fields.

## Dependencies
Depends on `..qemu_config.QemuArchParams`, an Alpha-capable kernel build, and `qemu-system-alpha` on the host path. The serial console assumptions depend on 8250 console support being selected.

## Integration points
Used by `kunit_kernel._default_qemu_config_path('alpha')` and `LinuxSourceTreeOperationsQemu`. The image path must match the Alpha kernel build output that `make ARCH=alpha` produces.

## Risks
The file has no SPDX header while most neighboring configs do. Missing host QEMU support, incompatible toolchains, or a kernel image path change will make `kunit.py --arch=alpha` fail at build or boot time.

## Test/build signals
Covered indirectly by KUnit tool checks that validate architecture config loading. A practical signal is `tools/testing/kunit/kunit.py run --arch=alpha` reaching the KTAP stream on `ttyS0`.
