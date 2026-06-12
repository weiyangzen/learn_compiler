# Research: sources/linux/arch/powerpc/sysdev/grackle.c

## Purpose
Contains platform helper code for the MPC106 "Grackle" northbridge, mainly to set up its indirect PCI configuration path and apply a couple of model-specific quirks.

## Important APIs/Data Structures
The only exported routine is `setup_grackle(struct pci_controller *hose)`. The notable private helper is `grackle_set_loop_snoop()`, which toggles the `GRACKLE_PICR1_LOOPSNOOP` bit via the indirect config path.

## Control Flow
`setup_grackle()` programs the host bridge using hard-coded config and data addresses through `setup_indirect_pci()`. It then applies two machine compatibility quirks: `PowerMac1,1` enables `PCI_REASSIGN_ALL_BUS`, and `AAPL,PowerBook1998` enables loop snooping through `grackle_set_loop_snoop()`.

## Dependencies
Depends on the generic indirect PCI helper in `indirect_pci.c`, Open Firmware machine compatibility checks, and PowerPC PCI bridge data structures.

## Integration Points
This file is board/bridge-specific glue used during PCI host bridge bring-up on Grackle-based Apple systems.

## Risks
The setup uses fixed MMIO addresses and hard-coded machine-compatible strings, so portability is intentionally narrow. The loop-snoop quirk is hidden behind platform checks, which can become stale if compatible naming changes.

## Test/Build Signals
The main signal is successful PCI enumeration on Grackle-based machines. There are no explicit tests in the file; correctness is inferred from bridge access and platform quirk behavior.
