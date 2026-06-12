# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/Makefile

## Purpose
Routes OcteonTX2 RVU networking build targets to the AF and NIC subdirectories based on Kconfig symbols.

## Important APIs/Data Structures
- `obj-$(CONFIG_OCTEONTX2_MBOX) += af/` builds mailbox support from the AF directory.
- `obj-$(CONFIG_OCTEONTX2_AF) += af/` builds Admin Function support.
- `obj-$(CONFIG_OCTEONTX2_PF) += nic/` builds the NIC PF/VF code located under `nic/`.

## Control Flow
Kbuild expands the conditional `obj-*` assignments according to the active configuration. The AF directory can be entered for mailbox-only builds and for full AF builds.

## Dependencies
Depends on Kconfig symbols from the adjacent `Kconfig` file. Kbuild handles de-duplication/aggregation of directory visits for selected objects.

## Integration Points
This file is the top-level handoff from Marvell Ethernet driver build rules into the OcteonTX2 AF and NIC component Makefiles.

## Risks
- Because both mailbox and AF point to `af/`, the AF sub-Makefile must correctly separate `rvu_mbox.o` from `rvu_af.o`.
- Missing VF-specific top-level entry means VF support relies on the NIC Makefile and PF symbol dependency.

## Test/Build Signals
Useful signals are successful kernel builds for mailbox-only, AF, and PF configurations, and inspection of generated modules showing `rvu_mbox`, `rvu_af`, and NIC objects included as expected.
