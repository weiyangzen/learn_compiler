# Research: sources/linux/tools/testing/kunit/qemu_configs/arm64.py

## Purpose
Defines the AArch64 QEMU profile for running KUnit tests on an arm64 kernel.

## Important APIs/data structures
`QEMU_ARCH` sets `linux_arch='arm64'`, `qemu_arch='aarch64'`, `kernel_path='arch/arm64/boot/Image.gz'`, `kernel_command_line='console=ttyAMA0'`, and `extra_qemu_params=['-machine', 'virt', '-cpu', 'max']`. Kconfig enables PL010 and PL011 serial console support.

## Control flow
The module is declarative. `LinuxSourceTree` imports it for `--arch=arm64`, adds the architecture Kconfig fragment, builds, then boots QEMU with the declared image and parameters.

## Dependencies
Depends on `..qemu_config`, a suitable arm64 compiler, `qemu-system-aarch64`, and arm64 kernel support for compressed `Image.gz` booting on the virt machine.

## Integration points
Feeds `LinuxSourceTreeOperationsQemu`; also interacts with user-provided `--qemu_args`, which are appended to `extra_qemu_params`.

## Risks
The profile assumes QEMU supports `-cpu max`. Older QEMU versions or kernel image naming changes may break boot before KUnit output is parsed.

## Test/build signals
Successful `kunit.py run --arch=arm64` should show KTAP on `ttyAMA0`; failures usually appear as QEMU startup errors or missing KTAP in `test.log`.
