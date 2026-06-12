# Research: sources/linux/tools/testing/kunit/qemu_configs/riscv32.py

## Purpose
Provides a 32-bit RISC-V QEMU profile for KUnit.

## Important APIs/data structures
`QEMU_ARCH` uses `linux_arch='riscv'`, `qemu_arch='riscv32'`, `kernel_path='arch/riscv/boot/Image'`, `kernel_command_line='console=ttyS0'`, and `extra_qemu_params=['-machine', 'virt']`. Kconfig selects nonportable RV32I, virt, 8250 console, and OF serial platform support.

## Control flow
Only dataclass construction happens at import. The generic KUnit QEMU operations handle building and running.

## Dependencies
Requires an RV32-capable RISC-V toolchain and `qemu-system-riscv32`.

## Integration points
Selected by `--arch=riscv32`, while make receives `ARCH=riscv`.

## Risks
`CONFIG_NONPORTABLE=y` and RV32 choices can conflict with distro toolchains or kernel defaults. Unlike the riscv64 profile, this file does not specify an OpenSBI firmware path.

## Test/build signals
`kunit.py run --arch=riscv32` should build an RV32 image and parse KTAP from `ttyS0`.
