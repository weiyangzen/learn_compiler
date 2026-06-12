# Research: sources/linux/drivers/char/xilinx_hwicap/Makefile

## Purpose
Defines the build composition for the Xilinx HWICAP driver family, packaging the common character-device frontend together with the FIFO-based and BRAM-buffer-based hardware backends into one kernel object.

## Important APIs/Data Structures
- `obj-$(CONFIG_XILINX_HWICAP) += xilinx_hwicap_m.o`: Kbuild entry that enables the driver when the config symbol is selected.
- `xilinx_hwicap_m-y := xilinx_hwicap.o fifo_icap.o buffer_icap.o`: composite object list that links the user-facing driver with both backend implementations.

## Control Flow
There is no runtime control flow in this file. During Kbuild evaluation, enabling `CONFIG_XILINX_HWICAP` causes Kbuild to compile the three constituent objects and link them into the module/object named `xilinx_hwicap_m.o`, making both transport implementations available to the platform probe code in `xilinx_hwicap.c`.

## Dependencies
- Kbuild and the `CONFIG_XILINX_HWICAP` configuration symbol.
- Source-level dependency on `xilinx_hwicap.c`, `fifo_icap.c`, and `buffer_icap.c`.

## Integration Points
This file is the build-time glue for the subsystem. It ensures the frontend file can choose between the `buffer_icap_config` and `fifo_icap_config` tables at runtime without needing separate modules for each hardware flavor.

## Risks
Because both backends are always linked together, stale references or mismatched prototypes across the three source files become link-time failures. Naming is also unusual (`xilinx_hwicap_m.o`), so refactors that assume one-object-per-source can break the build graph.

## Test/Build Signals
The main signal is successful Kbuild resolution and linkage when `CONFIG_XILINX_HWICAP` is enabled. Link failures around missing backend symbols or changed object names would surface here immediately.
