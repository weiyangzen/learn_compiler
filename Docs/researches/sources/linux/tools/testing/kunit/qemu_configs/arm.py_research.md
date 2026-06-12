# Research: sources/linux/tools/testing/kunit/qemu_configs/arm.py

## Purpose
Provides the ARM 32-bit QEMU configuration used by KUnit for non-UML execution.

## Important APIs/data structures
Exports `QEMU_ARCH = QemuArchParams(...)` with `linux_arch='arm'`, `qemu_arch='arm'`, `kernel_path='arch/arm/boot/zImage'`, `kernel_command_line='console=ttyAMA0'`, and `extra_qemu_params=['-machine', 'virt']`. The embedded Kconfig enables the virt platform and PL010/PL011 serial consoles.

## Control flow
Importing the module only creates the dataclass instance. `kunit_kernel` then consumes its values to extend `.kunitconfig`, build for `ARCH=arm`, and pass the zImage to QEMU.

## Dependencies
Depends on `QemuArchParams`, an ARM cross compiler when the host cannot build ARM natively, and `qemu-system-arm`. Console output depends on AMBA serial drivers.

## Integration points
Selected by `--arch=arm` unless `--qemu_config` overrides it. Its QEMU machine and console settings must stay aligned with Linux ARM virt support.

## Risks
If the ARM virt defaults or serial driver names change, KUnit can boot without visible KTAP output. Extra QEMU args supplied by the CLI append to this base profile and may conflict with `-machine virt`.

## Test/build signals
The main validation is `kunit.py run --arch=arm --cross_compile=<prefix>`. Tool unit tests exercise config loading paths but do not boot this architecture.
