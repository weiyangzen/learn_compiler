# Research: sources/linux/drivers/misc/mei/Makefile

## Purpose
This Makefile defines how the MEI core, transports, debug support, and client subdrivers are built.

## Important APIs/Data Structures
`mei.o` is composed from `init.o`, `hbm.o`, `interrupt.o`, `client.o`, `main.o`, `dma-ring.o`, `bus.o`, and `bus-fixup.o`, with `debugfs.o` added under `CONFIG_DEBUG_FS`. Separate objects are defined for ME PCI, GSC auxiliary, CSC PCI, TXE PCI, HDCP, PXP, GSC proxy, Late Binding, and VSC modules.

## Control Flow
There is no runtime flow. The file controls object composition and conditional compilation for the MEI stack.

## Dependencies
It follows the Kconfig symbols from `Kconfig`. Event tracing adds `mei-trace.o` and a source include path. Subdirectories are entered for HDCP, PXP, and GSC proxy when enabled.

## Integration Points
The core `mei.o` exports the MEI client bus and client APIs used by proxy/client drivers. Transport modules such as `mei-me.o` and `mei-gsc.o` instantiate `struct mei_device` implementations consumed by the shared core.

## Risks
Object ordering matters for module composition but not strongly for C linkage. Missing symbols usually indicate Kconfig mismatches or a transport/client object built without the core.

## Test/Build Signals
Expected build artifacts are modules or built-ins corresponding to selected `CONFIG_INTEL_MEI*` symbols. Debugfs support appears only when `CONFIG_DEBUG_FS` adds `debugfs.o`.
