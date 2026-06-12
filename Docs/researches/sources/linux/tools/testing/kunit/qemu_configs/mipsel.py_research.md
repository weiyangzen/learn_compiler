# Research: sources/linux/tools/testing/kunit/qemu_configs/mipsel.py

## Purpose
Defines the 32-bit little-endian MIPS Malta profile for KUnit QEMU execution.

## Important APIs/data structures
Exports `QEMU_ARCH` with `linux_arch='mips'`, `qemu_arch='mipsel'`, `kernel_path='vmlinuz'`, `kernel_command_line='console=ttyS0'`, and `extra_qemu_params=['-M', 'malta']`. Kconfig selects 32-bit, little endian, Malta, 8250 serial console, and power reset support.

## Control flow
The module only creates `QEMU_ARCH`. The KUnit kernel wrapper consumes it during `LinuxSourceTree` setup.

## Dependencies
Requires `qemu-system-mipsel`, a little-endian MIPS compiler, and Malta kernel support.

## Integration points
User-facing selection is `--arch=mipsel`; kernel build selection remains `ARCH=mips`.

## Risks
Boot failures can come from endian/toolchain mismatch or an unexpected MIPS boot artifact path. Serial console loss results in parser failure rather than an explicit architecture error.

## Test/build signals
Validated by running `kunit.py run --arch=mipsel` and seeing KTAP parsed from `ttyS0`.
