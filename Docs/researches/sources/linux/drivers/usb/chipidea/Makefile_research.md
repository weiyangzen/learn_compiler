# Research: sources/linux/drivers/usb/chipidea/Makefile

## Purpose
The Makefile maps ChipIdea Kconfig symbols to compiled objects and sets trace include flags required by generated tracepoint code.

## Important APIs/Data Structures
The aggregate module/object is `ci_hdrc.o`. Its base objects are `core.o`, `otg.o`, `debug.o`, and `ulpi.o`. Conditional objects include `udc.o` and `trace.o` for gadget mode, `host.o` for host mode, and `otg_fsm.o` for OTG FSM support. Glue objects are built separately for generic USB2, MSM, NPCM, PCI, i.MX, and Tegra.

## Control Flow
There is no runtime flow. Kbuild evaluates `obj-*` and `ci_hdrc-*` variables from Kconfig selections. `CFLAGS_trace.o := -I$(src)` makes `define_trace.h` able to locate `trace.h` by the `TRACE_INCLUDE_PATH` used there.

## Dependencies
This file depends on Kbuild conventions and the Kconfig symbols defined in `Kconfig`. It assumes trace generation is handled by the Linux tracing build infrastructure.

## Integration Points
Role stubs in headers match the conditional object inclusion here. Platform glue drivers call exported core APIs from `core.o`, so they are built as separate objects/modules but depend on the core symbol availability.

## Risks
If a source file is added but not listed here, Kconfig may enable a feature with missing implementation. The trace include flag is easy to break if trace headers move. Platform glue listed as `obj-*` can be built without being part of `ci_hdrc.o`, so module load ordering matters through exported symbols.

## Test/Build Signals
Build signals include correct object inclusion for each config combination and no trace header lookup failures. `modinfo` or build artifacts should show `ci_hdrc` plus selected glue modules.
