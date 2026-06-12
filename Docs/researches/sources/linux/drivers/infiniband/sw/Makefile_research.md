# Research: sources/linux/drivers/infiniband/sw/Makefile

## Purpose
This Makefile connects software RDMA providers to the kernel InfiniBand software-driver build directory. It selects rdmavt, RXE, and SIW subdirectories based on configuration symbols.

## Important APIs/Data Structures
The build rules are `obj-$(CONFIG_INFINIBAND_RDMAVT) += rdmavt/`, `obj-$(CONFIG_RDMA_RXE) += rxe/`, and `obj-$(CONFIG_RDMA_SIW) += siw/`.

## Control Flow
There is no runtime flow. Kbuild descends into the enabled software-provider subdirectories during compilation.

## Dependencies
It depends on the three Kconfig symbols being defined elsewhere in the RDMA subsystem. This report only covers the listed Makefile, not the RXE/SIW implementations.

## Integration Points
The file is the parent build integration point for `sw/rdmavt`, including the requested rdmavt subset. Enabling `CONFIG_INFINIBAND_RDMAVT` causes the rdmavt Makefile to build the shared verbs transport library.

## Risks
Incorrect object rules can silently omit a provider from builds. Adding new software providers requires updating this parent directory.

## Test/Build Signals
Build with each symbol enabled/disabled and confirm Kbuild enters only the expected subdirectories. A module build for rdmavt should show `drivers/infiniband/sw/rdmavt/` being compiled when configured.
