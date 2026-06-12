# Research: sources/linux/drivers/dibs/Kconfig

## Purpose
Defines the build-time configuration surface for the DIBS subsystem. It introduces the core `DIBS` option and the optional `DIBS_LO` loopback backend used for in-kernel testing and same-OS communication.

## Important APIs/data structures
- `config DIBS`: tristate gate for the class driver.
- `config DIBS_LO`: boolean option for the software loopback transport.
- Kconfig dependency metadata: `DIBS_LO` depends on `DIBS`.

## Control flow
Kconfig contributes no runtime logic. Its control flow is selection-driven: enabling `DIBS` causes the `drivers/dibs` objects in the matching Makefile to build, and enabling `DIBS_LO` additionally pulls in the loopback implementation.

## Dependencies
- Kconfig language and kernel configuration system.
- The downstream `drivers/dibs/Makefile`, which consumes `CONFIG_DIBS` and `CONFIG_DIBS_LO`.

## Integration points
- Advertises the module name `dibs` to users and integrators.
- Documents that DIBS is intended as an abstraction between DIBS devices and DIBS clients such as SMC.
- Enables architecture-independent testing through the `lo` software device when `DIBS_LO` is selected.

## Risks
- `DIBS_LO` is not a module option here, so loopback behavior is tightly coupled to the core selection.
- The help text frames loopback as a test aid; consumers relying on it in production would be outside the obvious intended path.

## Test/build signals
- Build signal: `CONFIG_DIBS=y/m` should emit the `dibs` module objects.
- Build signal: `CONFIG_DIBS_LO=y` should add the loopback object to the core build.
- Test signal: the help text explicitly points to loopback as the convenient path for client testing.
