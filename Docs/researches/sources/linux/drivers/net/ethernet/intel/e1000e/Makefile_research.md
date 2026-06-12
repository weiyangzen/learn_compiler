# Research: sources/linux/drivers/net/ethernet/intel/e1000e/Makefile

## Purpose
This Makefile defines how the Intel e1000e driver is built inside the Linux kernel tree. It sets include paths for local headers, wires the `CONFIG_E1000E` Kconfig option to the `e1000e.o` module/built-in object, and lists the source objects that compose the driver.

## Important APIs/Data Structures
- `ccflags-y += -I$(src)` and `subdir-ccflags-y += -I$(src)` make local headers such as `e1000.h`, `hw.h`, `82571.h`, and trace include files visible during compilation.
- `obj-$(CONFIG_E1000E) += e1000e.o` connects the driver object to the kernel build configuration.
- `e1000e-y := 82571.o ich8lan.o 80003es2lan.o mac.o manage.o nvm.o phy.o param.o ethtool.o netdev.o ptp.o` defines the composite object membership.

## Control Flow
There is no runtime control flow. Build control is declarative: if `CONFIG_E1000E` is enabled, Kbuild links the listed objects into `e1000e.o`. The object order puts chip-family implementations before generic helper modules and includes `ethtool.o`, `netdev.o`, and `ptp.o` as part of the same driver.

## Dependencies
This file depends on Linux Kbuild conventions and the Kconfig symbol `CONFIG_E1000E`. It assumes all listed `.c` sources exist in the same directory and can include local headers using `$(src)`. Trace support in `e1000e_trace.h` also relies on local include-path handling because the trace header sets `TRACE_INCLUDE_PATH .`.

## Integration Points
The Makefile is the build integration point between this driver directory and the kernel build system. It determines whether `82571.c`, `ethtool.c`, and the shared helper files are present in the final driver. It also ensures local source-tree headers resolve consistently for both direct compilation and generated tracepoint code.

## Risks
Removing an object from `e1000e-y` can leave operation tables, generic helpers, netdev entry points, or ethtool hooks unresolved at link time. Changing include flags can break local header discovery, especially for tracepoint generation. Object membership changes may compile but drop runtime features such as PTP, ethtool operations, or a hardware family.

## Test/Build Signals
The main signal is a successful kernel or module build with `CONFIG_E1000E=m` or `CONFIG_E1000E=y`. Link errors for exported `e1000_info` records, ethtool setup, PTP functions, or generic PHY/NVM helpers indicate object-list problems. Trace include failures would point to include-path regressions.
