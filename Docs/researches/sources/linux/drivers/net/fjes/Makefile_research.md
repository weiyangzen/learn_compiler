# Research: sources/linux/drivers/net/fjes/Makefile

## Purpose

This Makefile defines how the FUJITSU Extended Socket (`fjes`) network driver is built by Kbuild. It gates the object on `CONFIG_FUJITSU_ES` and lists the compilation units that form the final `fjes.o` module or built-in object.

## Important APIs/Data Structures

- `obj-$(CONFIG_FUJITSU_ES) += fjes.o` registers the driver object with Kbuild when the configuration symbol is enabled.
- `fjes-objs` aggregates `fjes_main.o`, `fjes_hw.o`, `fjes_ethtool.o`, `fjes_trace.o`, and `fjes_debugfs.o` into the linked driver.
- There are no runtime APIs or C data structures in this file; its important contract is build composition.

## Control Flow

- During kernel build, Kbuild evaluates `CONFIG_FUJITSU_ES`.
- If enabled, Kbuild compiles the listed C files into their object files and links them as `fjes.o`.
- `fjes_trace.o` provides tracepoint definitions, while the other objects provide module init, hardware access, ethtool, and debugfs support.

## Dependencies

- The Kbuild system and the `CONFIG_FUJITSU_ES` Kconfig symbol.
- The listed source files in the same directory.
- Header dependencies pulled by those C files, especially `fjes.h`, `fjes_hw.h`, `fjes_regs.h`, and `fjes_trace.h`.

## Integration Points

- This file is the build integration point between the network driver directory and the kernel build.
- It ensures optional debugfs support is compiled as part of the same object, with runtime functions stubbed by `fjes.h` when debugfs is disabled.
- It links `fjes_trace.o` so `CREATE_TRACE_POINTS` instantiates the trace events declared in `fjes_trace.h`.

## Risks

- Omitting `fjes_trace.o` would leave tracepoint definitions unresolved or uninstantiated.
- Omitting `fjes_debugfs.o` would break debugfs helper references when `CONFIG_DEBUG_FS` is enabled.
- Adding objects in the wrong order is usually harmless for Kbuild, but missing a required object will surface as link failures.
- The build is controlled entirely by `CONFIG_FUJITSU_ES`; an incorrect Kconfig dependency would compile the driver on unsupported platforms.

## Test/Build Signals

- Build signal: enabling `CONFIG_FUJITSU_ES` should produce `drivers/net/fjes/fjes.o` from all five object files.
- Link signal: module init/exit, hardware helpers, ethtool ops, tracepoints, and debugfs symbols should resolve within the aggregate object.
- Configuration signal: disabling `CONFIG_FUJITSU_ES` should omit the driver from the build.
- Failure signal: unresolved `trace_fjes_*`, `fjes_hw_*`, `fjes_set_ethtool_ops`, or `fjes_dbg_*` symbols indicates an aggregation mismatch.
