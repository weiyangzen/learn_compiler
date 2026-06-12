# Research: sources/linux/tools/testing/kunit/qemu_configs/powerpc32.py

## Purpose
Defines a 32-bit big-endian PowerPC QEMU profile for KUnit.

## Important APIs/data structures
`QEMU_ARCH` uses `linux_arch='powerpc'`, `qemu_arch='ppc'`, `kernel_path='vmlinux'`, `kernel_command_line='console=ttyS0'`, and `extra_qemu_params=['-M', 'g3beige', '-cpu', 'max']`. Kconfig selects PPC32, big endian, CUDA, and PMAC Zilog serial console options.

## Control flow
No functions are defined. Importing the file provides the dataclass to `kunit_kernel`.

## Dependencies
Requires `qemu-system-ppc`, a PowerPC 32-bit build path, and g3beige machine support.

## Integration points
Selected by `--arch=powerpc32` but builds with `ARCH=powerpc`.

## Risks
The profile depends on a legacy machine and serial stack, so QEMU/kernel compatibility can be brittle. `-cpu max` may differ across QEMU versions.

## Test/build signals
A passing run is `kunit.py run --arch=powerpc32` producing KUnit KTAP through the configured console.
