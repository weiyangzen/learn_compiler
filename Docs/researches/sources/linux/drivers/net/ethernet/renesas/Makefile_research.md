# Research: sources/linux/drivers/net/ethernet/renesas/Makefile

## Purpose
This Makefile maps Renesas Ethernet Kconfig symbols to compiled driver objects. It also declares composite objects for drivers split across multiple source files.

## Important APIs and Data Structures
- `obj-$(CONFIG_SH_ETH) += sh_eth.o` builds the SuperH Ethernet driver.
- `ravb-objs := ravb_main.o ravb_ptp.o` combines the AVB core and AVB PTP implementation into `ravb.o`.
- `rswitch-objs := rswitch_main.o rswitch_l2.o` combines the R-Switch core and L2 offload support into `rswitch.o`.
- `obj-$(CONFIG_RENESAS_GEN4_PTP) += rcar_gen4_ptp.o` builds the shared Gen4 PTP object.
- `obj-$(CONFIG_RTSN) += rtsn.o` builds Ethernet-TSN support.

## Control Flow
Kbuild reads the Makefile after Kconfig has selected symbols. Enabled symbols add their objects to the directory build. Composite object variables cause Kbuild to compile the listed translation units and link them into a single module or built-in object named by the variable prefix.

## Dependencies
This file depends on the symbols defined in `sources/linux/drivers/net/ethernet/renesas/Kconfig`. It assumes that `ravb_main.c` exports or directly links with symbols in `ravb_ptp.c`, and that `rswitch_main.o` supplies the R-Switch core symbols consumed by `rswitch_l2.o`.

## Integration Points
The Makefile is the build integration point for the Renesas source files in this directory. `ravb_ptp.c` is not independently selectable; it is always part of `ravb.o`. `rswitch_l2.c` is not independently selectable; it is always part of `rswitch.o`. `rcar_gen4_ptp.o` is separately controlled so multiple drivers can use its exported symbols.

## Risks
Composite object ordering matters when init/exit or symbol references assume companion files are linked. If a source file is added to Kconfig but not the Makefile, configuration succeeds but build output is missing. Conversely, Makefile entries under too-broad symbols can compile code without its intended dependencies.

## Test and Build Signals
Build signals are the presence of `ravb.o` containing both `ravb_main.o` and `ravb_ptp.o`, `rswitch.o` containing both `rswitch_main.o` and `rswitch_l2.o`, and successful standalone compilation of `rcar_gen4_ptp.o` when `CONFIG_RENESAS_GEN4_PTP` is enabled or selected.
