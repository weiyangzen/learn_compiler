# Research: sources/linux/drivers/infiniband/hw/hfi1/Kconfig

## Purpose

`Kconfig` defines the kernel configuration options for building the HFI1 low-level InfiniBand/RDMA driver and two optional SDMA debug features.

## Important APIs and Data Structures

- `CONFIG_INFINIBAND_HFI1` is a tristate option labeled "Cornelis OPX Gen1 support".
- `CONFIG_HFI1_DEBUG_SDMA_ORDER` enables unit-test-oriented SDMA completion ordering debug behavior.
- `CONFIG_SDMA_VERBOSITY` enables verbose SDMA debug output.

No C data structures are defined in this file; its main API is the Kconfig symbol contract consumed by the kernel build system and preprocessor conditionals.

## Control Flow

Selecting `INFINIBAND_HFI1` makes the hfi1 module eligible to build. The option depends on `X86_64`, `INFINIBAND_RDMAVT`, `I2C`, and not `UML`, and it selects `MMU_NOTIFIER`, `CRC32`, and `I2C_ALGOBIT`.

The two debug booleans depend on `INFINIBAND_HFI1` and default to disabled. They do not directly build separate objects in the listed Makefile, so their effects are expected through conditional compilation in source files outside this specific Kconfig file.

## Dependencies

The driver configuration depends on a 64-bit x86 architecture, the RDMAVT RDMA verbs transport layer, I2C support, and a non-UML kernel. It pulls in MMU notifier support, CRC32 helpers, and bit-banged I2C algorithm support.

## Integration Points

The symbol `CONFIG_INFINIBAND_HFI1` is consumed by the local Makefile to include `hfi1.o` in the build. The selected subsystems indicate integration with memory invalidation, CRC computation, and I2C-attached device components. Debug symbols can alter SDMA behavior in driver source paths.

## Risks

- Dependency changes can make the driver visible on unsupported platforms or hide it from valid build configurations.
- Because `INFINIBAND_HFI1` selects dependencies, enabling it can pull additional kernel features into minimal configurations.
- Debug symbols default off; tests that depend on SDMA ordering or verbosity instrumentation must explicitly enable them.

## Test and Build Signals

- `CONFIG_INFINIBAND_HFI1=m` or `=y` should cause the hfi1 object list in the Makefile to build.
- Configuration validation should confirm the option is unavailable under UML and unavailable without `INFINIBAND_RDMAVT` or `I2C`.
- Debug-build validation should compile with `CONFIG_HFI1_DEBUG_SDMA_ORDER=y` and `CONFIG_SDMA_VERBOSITY=y` to catch conditional-code drift.
