# Research: sources/linux/drivers/ata/pata_rdc.c
## Purpose
This file implements libata support for later RDC PATA controllers. It programs both classic PIO/MWDMA timings and UDMA clocking, while also preserving and restoring controller configuration that firmware provides for cable detection.

## Important APIs/Data Structures
`struct rdc_host_priv` stores the saved IOCFG register used later for cable-detect interpretation and detach-time restoration. Runtime behavior is driven by `rdc_pata_cable_detect()`, `rdc_pata_prereset()`, `rdc_set_piomode()`, `rdc_set_dmamode()`, `rdc_init_one()`, and `rdc_remove_one()`, with a file-scoped `rdc_lock` serializing timing updates.

## Control Flow
Probe enables the PCI device, saves IOCFG from register `0x54`, prepares a two-port BMDMA host, forces INTx on, enables parallel scan, and activates the host. During operation, the mode callbacks grab `rdc_lock`, update master or slave timing registers and UDMA enable bits, and on module removal `rdc_remove_one()` restores the saved IOCFG before handing the rest of teardown to libata.

## Dependencies
The driver depends on PCI config-space access, libata BMDMA32 helpers, a global spinlock for serialization, and firmware-initialized cable-detect state. It includes `linux/dmi.h`, but the actual code path in this file is centered on PCI and libata rather than DMI-based quirk handling.

## Integration Points
The PCI table covers the supported RDC device IDs, and the `ATA_HOST_PARALLEL_SCAN` host flag tells libata that both ports can be scanned in parallel. Cable detection feeds into libata's mode negotiation by translating saved firmware IOCFG bits into `ATA_CBL_PATA40` versus `ATA_CBL_PATA80`.

## Risks
The driver trusts firmware-saved IOCFG for cable detection rather than probing the cable itself, so bad firmware state can mislead transfer-mode negotiation. The timing callbacks also use one global lock for all instances, which is safe but means every RDC controller in the system shares one serialization point for mode updates.

## Test/Build Signals
A successful remove path should restore IOCFG, which is a useful lifecycle signal that the driver is not leaving controller-global state behind. The standard libata PCI PM hooks and the explicit version print are the main conventional build/runtime markers.
