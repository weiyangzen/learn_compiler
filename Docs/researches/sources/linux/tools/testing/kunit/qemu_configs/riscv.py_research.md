# Research: sources/linux/tools/testing/kunit/qemu_configs/riscv.py

## Purpose
Defines the 64-bit RISC-V QEMU profile for KUnit, including an OpenSBI firmware requirement check.

## Important APIs/data structures
Defines `OPENSBI_FILE`, `OPENSBI_PATH`, checks that the firmware exists, and exports `QEMU_ARCH` with `linux_arch='riscv'`, `qemu_arch='riscv64'`, `kernel_path='arch/riscv/boot/Image'`, `kernel_command_line='console=ttyS0'`, and virt/rv64/OpenSBI QEMU parameters. Kconfig enables virt, 8250 serial, OF serial, SBI v0.1, and early SBI console support.

## Control flow
At import time, the file verifies `/usr/share/qemu/opensbi-riscv64-generic-fw_dynamic.bin`. If missing, it prints guidance and exits the process; otherwise it constructs `QEMU_ARCH`.

## Dependencies
Depends on `os`, `sys`, `QemuArchParams`, `qemu-system-riscv64`, and the OpenSBI firmware path shipped by common QEMU packages.

## Integration points
Selected by `--arch=riscv`. Its import-time firmware check runs inside `kunit_kernel._get_qemu_ops()`, before any build begins.

## Risks
The hard-coded firmware path is distribution-sensitive and `sys.exit()` during import can terminate the whole KUnit tool. Users with firmware elsewhere must edit the file or override with `--qemu_config`.

## Test/build signals
A successful run first gets past the OpenSBI path check, then boots `-machine virt -cpu rv64` and produces KTAP over `ttyS0`.
