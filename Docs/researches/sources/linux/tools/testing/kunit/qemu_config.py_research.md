# Research: sources/linux/tools/testing/kunit/qemu_config.py

## Purpose
Defines the shared dataclass schema used by all KUnit QEMU architecture profiles.

## Important APIs/data structures
Exports frozen dataclass `QemuArchParams` with fields `linux_arch`, `kconfig`, `qemu_arch`, `kernel_path`, `kernel_command_line`, `extra_qemu_params`, and default `serial='stdio'`.

## Control flow
No executable control flow beyond class definition. Architecture modules instantiate this dataclass and export it as `QEMU_ARCH`.

## Dependencies
Uses Python dataclasses and `typing.List`. Consumed by `kunit_kernel.LinuxSourceTreeOperationsQemu`.

## Integration points
Acts as the contract between `qemu_configs/*.py` and `kunit_kernel._get_qemu_ops()`. The fields map directly to make architecture, Kconfig merge content, QEMU binary suffix, kernel image path, command line, extra QEMU args, and serial backend.

## Risks
Although the dataclass is frozen, `extra_qemu_params` is a mutable list and can still be extended by callers. Schema changes require updating every architecture profile.

## Test/build signals
Architecture import and `LinuxSourceTree` tests provide indirect coverage. Runtime validation occurs when `kunit.py --arch=<name>` imports a profile and constructs a QEMU command.
