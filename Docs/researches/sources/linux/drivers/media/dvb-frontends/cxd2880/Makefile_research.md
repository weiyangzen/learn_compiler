# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/Makefile

## Purpose
Lists the object files that make up the CXD2880 frontend module and wires them to `CONFIG_DVB_CXD2880`.

## Important APIs/Data Structures
`cxd2880-objs` aggregates common helpers, SPI device access, register I/O, integration init, tuner-demod core, DVB-T/DVB-T2 tuning, and monitor implementations. `obj-$(CONFIG_DVB_CXD2880) += cxd2880.o` creates the final module or built-in object.

## Control Flow
Kbuild compiles each listed `.o` and links them into `cxd2880.o` when the Kconfig symbol is enabled. This gives one module-level artifact containing both low-level SPI transport and demodulator control logic.

## Dependencies
Depends on Kbuild, the Kconfig symbol from the sibling `Kconfig`, and the C files listed here. The list includes `cxd2880_top.o`, which is outside this work item's source-file scope but is part of the build aggregation.

## Integration Points
The Makefile is the bridge between source layout and media frontend build. It ensures that headers such as `cxd2880_tnrdmd.h` have matching compiled implementations available at link time.

## Risks
Omitting one object can produce unresolved symbols or incomplete runtime behavior. Ordering rarely matters for linking here, but missing monitor/tuning objects would break exported helper calls.

## Test/Build Signals
`make M=drivers/media/dvb-frontends/cxd2880` or a full kernel build with `CONFIG_DVB_CXD2880=m/y` should produce `cxd2880.o` without unresolved symbols.
