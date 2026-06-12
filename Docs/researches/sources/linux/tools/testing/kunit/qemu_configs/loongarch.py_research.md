# Research: sources/linux/tools/testing/kunit/qemu_configs/loongarch.py

## Purpose
Adds LoongArch QEMU support for KUnit.

## Important APIs/data structures
`QEMU_ARCH` uses `linux_arch='loongarch'`, `qemu_arch='loongarch64'`, `kernel_path='arch/loongarch/boot/vmlinux.elf'`, and `kernel_command_line='console=ttyS0 kunit_shutdown=poweroff'`. Kconfig disables `CONFIG_EFI_STUB`, enables generic PCI host, pvpanic, 8250 serial, and OF serial platform support. Extra QEMU params select `virt`, `pvpanic-pci`, and `-cpu max`.

## Control flow
Declarative import only. The command-line already contains `kunit_shutdown=poweroff`, so `LinuxSourceTreeOperationsQemu` will not append its default reboot shutdown mode.

## Dependencies
Requires LoongArch kernel build support, a cross compiler when needed, and `qemu-system-loongarch64` with virt and pvpanic support.

## Integration points
Connected to `kunit.py --arch=loongarch` through the qemu config directory. The pvpanic device supports orderly shutdown behavior expected by the KUnit runner.

## Risks
The profile relies on newer QEMU devices and LoongArch support. The explicit `kunit_shutdown=poweroff` differs from most profiles and must remain compatible with runner timeout handling.

## Test/build signals
Successful boot should produce KTAP on `ttyS0` and power off cleanly after KUnit execution.
