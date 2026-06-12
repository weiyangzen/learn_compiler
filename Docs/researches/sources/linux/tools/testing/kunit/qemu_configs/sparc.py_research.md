# Research: sources/linux/tools/testing/kunit/qemu_configs/sparc.py

## Purpose
Provides the 32-bit SPARC QEMU profile for KUnit.

## Important APIs/data structures
`QEMU_ARCH` sets `linux_arch='sparc'`, `qemu_arch='sparc'`, `kernel_path='arch/sparc/boot/zImage'`, `kernel_command_line='console=ttyS0 mem=256M'`, and `extra_qemu_params=['-m', '256']`. Kconfig disables `CONFIG_KUNIT_FAULT_TEST`, selects SPARC32, and enables Sun Zilog serial console support.

## Control flow
No functions are present; import exposes the dataclass to the KUnit kernel runner.

## Dependencies
Requires `qemu-system-sparc`, SPARC32 build support, and the Sun Zilog serial driver.

## Integration points
Selected by `--arch=sparc`. The memory size is specified both in kernel command line and QEMU args.

## Risks
Disabling `CONFIG_KUNIT_FAULT_TEST` means this profile intentionally cannot run every possible KUnit test. Memory constraints or serial driver changes can affect boot and parsing.

## Test/build signals
`kunit.py run --arch=sparc` should complete with KTAP over `ttyS0`; tests depending on fault injection may be absent or skipped.
