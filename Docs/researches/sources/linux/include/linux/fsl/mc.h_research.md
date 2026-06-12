# Research: sources/linux/include/linux/fsl/mc.h

## Purpose
`mc.h` exposes the public Freescale/NXP Management Complex bus interface for DPAA2-style MC objects, portals, resources, IRQs, and management commands.

## Important APIs/Data Structures
`struct fsl_mc_driver` defines MC bus drivers. `enum fsl_mc_pool_type`, `struct fsl_mc_resource`, and `struct fsl_mc_device_irq` model allocatable resources and IRQs. `struct fsl_mc_obj_desc` and `struct fsl_mc_device` describe MC objects. Command helpers operate on `struct fsl_mc_command` headers and responses. `struct fsl_mc_io` represents an MC portal with mutex or raw spinlock serialization. APIs cover command send, driver registration, version lookup, portal allocation/free, object allocation/free, MSI domain creation, IRQ allocation/free, endpoint lookup, DPRC scan/setup/cleanup/reset, DPBP operations, generic object open/close/reset, and DPCON operations/notifications.

## Control Flow
Drivers register on the MC bus, probe matched MC devices, allocate portals or pool resources, send commands with tokens, configure IRQs/endpoints, and clean up during removal or container rescans.

## Dependencies
It includes device, module device-table, interrupt, and UAPI MC headers, and references IRQ/MSI domains.

## Integration Points
FSL MC bus core, DPRC container management, DPBP/DPCON object drivers, IOMMU/DMA, IRQ domains, and module driver infrastructure integrate here.

## Risks
Portal serialization differs for atomic and non-atomic contexts. Token, command-header endian conversion, resource-pool ownership, and device type checks must be exact.

## Test/Build Signals
`CONFIG_FSL_MC_BUS` builds, MC object probe/remove, portal command tests, IRQ allocation, DPRC rescans, DPBP/DPCON open/close/reset, and endpoint discovery validate the header.
