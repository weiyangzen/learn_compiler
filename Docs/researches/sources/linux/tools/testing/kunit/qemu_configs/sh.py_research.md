# Research: sources/linux/tools/testing/kunit/qemu_configs/sh.py

## Purpose
Defines the SuperH SH4 QEMU profile for KUnit.

## Important APIs/data structures
`QEMU_ARCH` sets `linux_arch='sh'`, `qemu_arch='sh4'`, `kernel_path='arch/sh/boot/zImage'`, `kernel_command_line='console=ttySC1'`, `serial='null'`, and extra params `['-machine', 'r2d', '-serial', 'mon:stdio']`. Kconfig selects SH7751R/R2D platform options, SCI serial, and command-line extension.

## Control flow
The module is declarative. `LinuxSourceTreeOperationsQemu` adds its `serial` field to the base QEMU command and then appends the extra serial monitor setting.

## Dependencies
Requires `qemu-system-sh4`, SH toolchain support, and R2D platform support in the kernel.

## Integration points
Selected by `--arch=sh`. The custom `serial='null'` plus `-serial mon:stdio` layout is a notable integration detail with the generic QEMU command builder.

## Risks
There are multiple serial arguments, so ordering matters. Console `ttySC1` must match the R2D emulated hardware or KUnit output is lost.

## Test/build signals
`kunit.py run --arch=sh` should boot the zImage and show KTAP through the monitor-backed serial stdio.
