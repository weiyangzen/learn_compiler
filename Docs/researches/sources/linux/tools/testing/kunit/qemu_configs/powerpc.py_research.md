# Research: sources/linux/tools/testing/kunit/qemu_configs/powerpc.py

## Purpose
Provides the default 64-bit big-endian PowerPC QEMU profile for KUnit.

## Important APIs/data structures
`QEMU_ARCH` sets `linux_arch='powerpc'`, `qemu_arch='ppc64'`, `kernel_path='vmlinux'`, `kernel_command_line='console=ttyS0'`, and `extra_qemu_params=['-M', 'pseries', '-cpu', 'power8']`. Kconfig selects PPC64, big endian, 8250 serial console, and HVC console.

## Control flow
Declarative import only. The KUnit kernel layer uses the dataclass to configure make and QEMU.

## Dependencies
Requires a PowerPC64-capable toolchain and `qemu-system-ppc64` with pseries/power8 support.

## Integration points
Selected by `--arch=powerpc`. Shares `ARCH=powerpc` with 32-bit and little-endian variants but uses a distinct QEMU target and CPU.

## Risks
Console routing can be sensitive on pseries. If QEMU or kernel defaults change away from `ttyS0`, KUnit output may be invisible.

## Test/build signals
`kunit.py run --arch=powerpc` should build `vmlinux`, boot pseries, and parse KUnit results.
