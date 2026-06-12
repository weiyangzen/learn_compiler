# Research: sources/linux/tools/testing/kunit/qemu_configs/mips64.py

## Purpose
Defines the 64-bit big-endian MIPS Malta QEMU profile for KUnit.

## Important APIs/data structures
`QEMU_ARCH` sets `linux_arch='mips'`, `qemu_arch='mips64'`, `kernel_path='vmlinuz'`, `kernel_command_line='console=ttyS0'`, and `extra_qemu_params=['-M', 'malta', '-cpu', '5KEc']`. Kconfig selects MIPS64 R2, 64-bit, big endian, Malta, 8250 console, and power reset support.

## Control flow
The file is declarative. Dynamic import by `kunit_kernel` provides parameters for config generation and QEMU execution.

## Dependencies
Requires `qemu-system-mips64`, MIPS64 toolchain support, and kernel Malta support.

## Integration points
The filename exposes the user-facing `--arch=mips64`, while the kernel `ARCH` remains `mips`.

## Risks
The fixed CPU model `5KEc` may not be available in all QEMU builds. Any mismatch between CPU, endian mode, and kernel config can lead to early boot failure.

## Test/build signals
Successful `kunit.py run --arch=mips64` should complete olddefconfig, build `vmlinuz`, and emit KTAP on `ttyS0`.
