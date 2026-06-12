# Research: sources/linux/tools/testing/kunit/qemu_configs/sparc64.py

## Purpose
Defines the 64-bit SPARC QEMU profile for KUnit.

## Important APIs/data structures
`QEMU_ARCH` uses `linux_arch='sparc'`, `qemu_arch='sparc64'`, `kernel_path='arch/sparc/boot/image'`, and `kernel_command_line='console=ttyS0 kunit_shutdown=poweroff'`. Kconfig selects 64-bit SPARC, PCI, and SUNSU serial console support.

## Control flow
The file only constructs `QEMU_ARCH`. Because the command line includes `kunit_shutdown=poweroff`, the generic QEMU layer does not append the default reboot mode.

## Dependencies
Requires `qemu-system-sparc64`, SPARC64 kernel build support, and the SUNSU console driver.

## Integration points
Selected by `--arch=sparc64`, while make uses `ARCH=sparc`.

## Risks
The image path differs from the 32-bit profile. Shutdown mode is poweroff-specific and must continue to work with QEMU exit behavior.

## Test/build signals
`kunit.py run --arch=sparc64` should boot `arch/sparc/boot/image`, emit KTAP, and exit by poweroff.
