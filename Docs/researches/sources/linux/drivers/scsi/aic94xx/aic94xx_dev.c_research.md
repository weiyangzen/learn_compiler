# Research: sources/linux/drivers/scsi/aic94xx/aic94xx_dev.c

## Purpose
This file manages hardware DDB entries for libsas domain devices discovered behind an AIC94xx adapter. It allocates/free device-context slots, initializes target/SATA/port-multiplier DDB layouts, and updates SATA NCQ DMA-mode state.

## Important APIs/data structures
Public entry points are `asd_dev_found()`, `asd_dev_gone()`, and `asd_set_dmamode()`. Internal helpers include `asd_get_ddb()`, `asd_free_ddb()`, `asd_set_ddb_type()`, `asd_init_target_ddb()`, `asd_init_sata()`, `asd_init_sata_tag_ddb()`, `asd_init_sata_pm_ddb()`, `asd_init_sata_pm_table_ddb()`, and `asd_init_sata_pm_port_ddb()`. The file uses DDB offset macros built with `offsetof()` for `asd_ddb_ssp_smp_target_port`, `asd_ddb_stp_sata_target_port`, `asd_ddb_sata_tag`, and `asd_ddb_sata_pm_port` fields.

## Control flow
`asd_dev_found()` locks `hw_prof.ddb_lock`, dispatches by libsas `dev_type`, and initializes one or more DDBs. A normal target path allocates a DDB, stores it in `dev->lldd_dev`, writes connection type, destination SAS address, queue heads/tails, DDB type, connection mask, SAS/STP/SATA flags, optional IT nexus timeout, and SATA state if applicable. SATA port multipliers allocate a parent target DDB plus a table DDB; PM ports allocate their own DDB and link into the table. `asd_set_dmamode()` programs NCQ tag masks/depth and allocates a SATA tag DDB, disabling NCQ on the ATA device if allocation fails. `asd_dev_gone()` frees the main and sister DDBs and clears `dev->lldd_dev`.

## Dependencies
The file depends on libsas `struct domain_device`, SAS/SATA device-type/protocol flags, ATA helpers such as `sas_to_ata_dev()`, `ata_id_has_ncq()`, and `ata_id_queue_depth()`, and hardware register helpers from `aic94xx_reg.h`. It also uses DDB layout definitions and constants from `aic94xx_sas.h` and adapter state from `aic94xx_hwi.h`.

## Integration points
`aic94xx_init.c` registers `asd_dev_found`, `asd_dev_gone`, and `asd_set_dmamode` in the `sas_domain_function_template`. Register accessors in `aic94xx_reg.h` perform the actual DDB site reads/writes through adapter context-memory windows. Task execution and TMF code later depend on `dev->lldd_dev` holding the hardware DDB number.

## Risks
DDB numbers are cast through `void *` in `dev->lldd_dev`, so pointer/integer width assumptions must remain valid. DDB 0 and `0xFFFF` are treated specially and not freed, making sentinel correctness important. `asd_get_ddb()` clears a fixed target-port structure size in dwords; layout changes could leave stale bytes. NCQ tag mask calculation `(1ULL << qdepth) - 1` must only see safe queue-depth values. All DDB mutations assume `ddb_lock` is held by public entry points.

## Test/build signals
Build signals include successful compilation against current libsas and libata APIs. Runtime tests should cover SSP/SMP targets, direct SATA, STP targets, SATA PM devices, PM ports, NCQ-capable and non-NCQ ATA devices, DDB exhaustion, and device removal freeing sister DDBs without touching DDB 0 or sentinel values.
