# Research: sources/linux/drivers/net/ethernet/freescale/Makefile

## Purpose
This Makefile maps Freescale Ethernet Kconfig symbols to built-in or module objects and descends into Freescale subdirectories for FMan, DPAA, DPAA2, and ENETC drivers.

## Important APIs/Data Structures
- `obj-$(CONFIG_FEC) += fec.o` with `fec-objs := fec_main.o fec_ptp.o` builds the FEC aggregate object.
- `obj-$(CONFIG_FEC_MPC52xx)` optionally includes `fec_mpc52xx_phy.o` when MDIO support is built in.
- `gianfar_driver-objs` and `ucc_geth_driver-objs` aggregate multi-file drivers.
- `obj-$(CONFIG_FSL_FMAN) += fman/`, `obj-$(CONFIG_FSL_DPAA_ETH) += dpaa/`, `obj-y += dpaa2/`, and `obj-y += enetc/` control subdirectory recursion.

## Control Flow
Kbuild expands object lists based on `CONFIG_*` symbols. The conditional `ifeq ($(CONFIG_FEC_MPC52xx_MDIO),y)` adds the MPC52xx MDIO object only for built-in MDIO support. DPAA2 and ENETC directories are always visited so their internal Makefiles can decide whether to emit objects.

## Dependencies
The file depends on configuration symbols defined in the sibling and nested Kconfig files. It assumes source files named by aggregate object lists exist in the same directory or subordinate directories.

## Integration Points
This is the build bridge between Kconfig selection and actual driver compilation. Nested Makefiles in `dpaa/`, `dpaa2/`, `fman/`, and `enetc/` receive control after this file recurses into them.

## Risks
- Always recursing into `dpaa2/` and `enetc/` is valid only if their Makefiles guard all real objects with symbols.
- Aggregate object names must remain synchronized with source file names; mismatches fail at build time.
- The conditional MPC52xx MDIO object only handles `y`, not modular MDIO as a separate object.

## Test/Build Signals
Build signals are successful Kbuild expansion for combinations such as FEC-only, Gianfar, UCC, DPAA, and DPAA2. `make drivers/net/ethernet/freescale/` or an architecture defconfig build should reveal missing object or symbol mismatches.
