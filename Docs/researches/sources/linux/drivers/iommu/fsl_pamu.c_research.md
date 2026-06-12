# Research: sources/linux/drivers/iommu/fsl_pamu.c

## Purpose
This file is the low-level Freescale/NXP PAMU hardware bring-up driver. It allocates and programs the shared primary PAACE table, secondary PAACE table, and operation mapping table, wires them into every PAMU register block found under the single `fsl,pamu` device-tree node, enables access-violation interrupts, disables hardware bypass, and initializes LIODNs described in device tree for identity-style DMA access.

## Important APIs/Data Structures
The exported control surface is `pamu_enable_liodn()`, `pamu_disable_liodn()`, `pamu_config_ppaace()`, `pamu_update_paace_stash()`, `get_ome_index()`, and `get_stash_id()`. Internal state includes global `ppaact`, `spaact`, `max_subwindow_count`, `probed`, `struct pamu_isr_data`, `struct ome`, and PAACE entries defined in `fsl_pamu.h`. `setup_omt()` builds static operation encodings for QMAN, FMAN, QMAN private, and CAAM.

## Control Flow
`arch_initcall(fsl_pamu_init)` finds the `fsl,pamu` node, registers a synthetic platform driver/device, calls `pamu_domain_init()`, and then triggers `fsl_pamu_probe()`. Probe maps PAMU and GUTS registers, installs `pamu_av_isr()`, allocates aligned table memory, optionally creates an erratum coherence subdomain, programs all PAMU register windows, builds the OMT, enables PAMU in GUTS, and calls `setup_liodns()`. The interrupt handler logs violation registers, clears status, and disables the offending LIODN or violation reporting for the disabled-LIODN erratum.

## Dependencies
It depends on Open Firmware helpers, big-endian MMIO accessors, platform devices, Freescale GUTS registers, PowerPC SVR constants, cache stash bindings, and PAACE/OME definitions from `fsl_pamu.h`. It also calls `pamu_domain_init()` from the domain integration file.

## Integration Points
The file feeds the Linux IOMMU domain layer through the exported PAMU LIODN operations. Device-tree `fsl,liodn`, cache, GUTS, LAW, and CCF nodes are runtime contracts. QMAN/BMAN/FMAN/CAAM behavior is encoded through OMT index selection and default LIODN setup.

## Risks
The driver assumes one PAMU node represents all PAMU blocks, table sizes are hard coded, and early init ordering matters for QMAN clients. Several paths use `BUG_ON()` in interrupt/error handling. `create_csd()` touches undocumented CSDID offsets and relies on erratum-specific SVR matching. `get_stash_id()` relies on complete cache hierarchy properties.

## Test/Build Signals
Build coverage requires the Freescale PAMU platform and PowerPC device-tree environment. Runtime signals include successful `arch_initcall`, lack of access-violation emergency logs, correct `fsl,liodn` programming, and IOMMU registration via `pamu_domain_init()`. No local KUnit or self-test hooks are present in this file.
