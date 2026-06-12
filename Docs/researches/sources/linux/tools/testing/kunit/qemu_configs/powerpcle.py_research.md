# Research: sources/linux/tools/testing/kunit/qemu_configs/powerpcle.py

## Purpose
Adds a 64-bit little-endian PowerPC QEMU profile for KUnit.

## Important APIs/data structures
`QEMU_ARCH` sets `linux_arch='powerpc'`, `qemu_arch='ppc64'`, `kernel_path='vmlinux'`, `kernel_command_line='console=ttyS0'`, and `extra_qemu_params=['-M', 'pseries', '-cpu', 'power8']`. Kconfig selects PPC64, little endian, and HVC console.

## Control flow
The file is declarative. `kunit_kernel` imports it and handles all execution logic.

## Dependencies
Requires little-endian PowerPC64 toolchain support and `qemu-system-ppc64`.

## Integration points
Selected by `--arch=powerpcle`, while the Linux make architecture is still `powerpc`.

## Risks
The Kconfig fragment lacks explicit 8250 serial options despite `console=ttyS0`, relying on pseries/HVC behavior and olddefconfig results. Console mismatch is the primary failure mode.

## Test/build signals
`kunit.py run --arch=powerpcle` should build and boot to visible KTAP; missing output points to console or endian/toolchain mismatch.
