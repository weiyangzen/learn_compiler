# Research: sources/linux/tools/testing/kunit/qemu_configs/mips.py

## Purpose
Defines the 32-bit big-endian MIPS Malta QEMU profile for KUnit.

## Important APIs/data structures
`QEMU_ARCH` uses `linux_arch='mips'`, `qemu_arch='mips'`, `kernel_path='vmlinuz'`, `kernel_command_line='console=ttyS0'`, and `extra_qemu_params=['-M', 'malta']`. Kconfig selects 32-bit, big endian, Malta, 8250 console, and syscon reset support.

## Control flow
Only constructs the dataclass on import. The KUnit kernel layer merges Kconfig and uses the QEMU fields to boot.

## Dependencies
Requires MIPS build tooling, `qemu-system-mips`, and Malta platform support in the kernel.

## Integration points
Selected by `--arch=mips`. The reset-related Kconfig supports the shutdown path used by automated KUnit runs.

## Risks
MIPS boot wrapper output location `vmlinuz` is assumed. Endianness and CPU defaults must match QEMU Malta expectations.

## Test/build signals
`kunit.py run --arch=mips` should build `ARCH=mips`, boot `-M malta`, and parse KTAP over `ttyS0`.
