# Research: sources/linux/arch/powerpc/platforms/83xx/km83xx.c

## Purpose
This file implements Keymile 83xx platform support, including optional QE/par_io configuration and a board-specific workaround for the MPC8360E `QE_ENET10` erratum.

## Important APIs/Data Structures
Key helpers are `quirk_mpc8360e_qe_enet10()`, `mpc83xx_km_setup_arch()`, and `mpc83xx_km_probe()`. The supported boards are enumerated in the `board[]` array consumed by the machine descriptor.

## Control Flow
Probe walks the compatibility list using `of_machine_is_compatible()`. Setup runs generic 83xx architecture setup, then when QUICC Engine support is built it finds `par_io`, initializes it, configures SPI and UCC nodes, and applies the erratum workaround if a `ucc_geth` network node is present. The erratum handler maps `par_io` registers and adjusts multiple output-delay fields based on the silicon revision.

## Dependencies
Depends on shared 83xx helpers, optional QUICC Engine/par_io support, OF lookup, and low-level SVR reads.

## Integration Points
Installed for `keymile,KMETER1` and `keymile,kmpbec8321`, with generic 83xx PCI/IPIC/restart/time hooks and shared device publication.

## Risks
The erratum workaround writes magic values into `par_io` registers and branches on exact revision numbers, so it is tightly tied to documented silicon behavior. QE/par_io setup is skipped entirely if those resources are absent.

## Test/Build Signals
Build signals include optional QUICC Engine linkage. Runtime signals are successful board probe, `par_io` configuration, and no warnings about missing nodes during erratum handling.
