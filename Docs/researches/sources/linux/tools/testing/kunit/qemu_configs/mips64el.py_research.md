# Research: sources/linux/tools/testing/kunit/qemu_configs/mips64el.py

## Purpose
Provides the 64-bit little-endian MIPS Malta QEMU profile for KUnit.

## Important APIs/data structures
`QEMU_ARCH` uses `linux_arch='mips'`, `qemu_arch='mips64el'`, `kernel_path='vmlinuz'`, `kernel_command_line='console=ttyS0'`, and `extra_qemu_params=['-M', 'malta', '-cpu', '5KEc']`. The Kconfig fragment selects MIPS64 R2, 64-bit, little endian, Malta, 8250 console, and reset support.

## Control flow
No control flow beyond dataclass construction. `kunit_kernel` handles import, config merge, make, and QEMU boot.

## Dependencies
Requires little-endian MIPS64 toolchain capability and `qemu-system-mips64el`.

## Integration points
Selected by `--arch=mips64el`; integrates with the same MIPS `ARCH=mips` build path used by related MIPS profiles.

## Risks
Endian-specific compiler prefixes and QEMU binary names are easy to mismatch. The `5KEc` CPU parameter is a host QEMU compatibility point.

## Test/build signals
`kunit.py run --arch=mips64el` should boot Malta and produce parsed KTAP on `ttyS0`.
