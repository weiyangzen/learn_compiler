# Research: sources/linux/drivers/scsi/csiostor/csio_init.h

## Purpose
`csio_init.h` exposes the OS integration surface shared by the csiostor initialization, interrupt, SCSI, local-node, and debugfs code. It declares driver metadata, FC transport templates, SCSI host lifecycle functions, INTx completion handlers, lnode request-control helpers, debugfs memory registration, and locked SCSI request-pool helpers.

## Important APIs/Data Structures
The header defines `CSIO_DRV_AUTHOR`, `CSIO_DRV_DESC`, and `CSIO_DRV_VERSION`. It declares `csio_fchost_attr_init()`, `csio_scsi_intx_handler()`, `csio_fwevt_intx_handler()`, `csio_lnodes_block_request()`, `csio_lnodes_unblock_request()`, port-specific block/unblock helpers, `csio_shost_init()`, `csio_shost_exit()`, `csio_lnodes_exit()`, and `csio_add_debugfs_mem()`.

The inline `csio_ln_to_shost()` converts an embedded `struct csio_lnode` back to its containing `struct Scsi_Host`. The inline request-pool helpers wrap `csio_get_scsi_ioreq()`, `csio_put_scsi_ioreq()`, list returns, and DDP-list returns with the required spinlocks.

## Control Flow
The header has no standalone runtime flow. Its declarations define how `csio_init.c` builds SCSI hosts, how `csio_isr.c` supplies INTx queue callbacks to the work-request layer, and how interrupt context returns SCSI I/O requests or DDP buffers safely to their pools.

## Dependencies
It depends on Linux PCI, Ethernet, SCSI, SCSI host, and FC transport headers, plus local SCSI, lnode, rnode, and hardware headers. The inline helpers require `struct csio_scsim` and `struct csio_ioreq` layout from `csio_scsi.h` and the hardware lock in `struct csio_hw`.

## Integration Points
`csio_init.c` implements most declared host and debugfs functions. `csio_isr.c` implements the INTx handlers and uses the locked put helpers while completing I/O in interrupt context. `csio_lnode.c` and FC transport code use `csio_ln_to_shost()` to reach the SCSI mid-layer host object.

## Risks
The locked helpers use different locks for different pools: SCSI ioreq freelist operations use `scsim->freelist_lock`, while DDP-list returns use `hw->lock`. Mixing these contracts can race with interrupt completion or error recovery. `csio_ln_to_shost()` assumes the lnode is embedded in `hostdata[0]` exactly as allocated by `scsi_host_alloc()` in `csio_shost_init()`.

## Test/Build Signals
Build should catch mismatches between declarations and implementations in `csio_init.c` and `csio_isr.c`. Runtime signals include INTx mode successfully dispatching SCSI and firmware-event queue callbacks, SCSI request objects returning to freelists without double completion, and `fc_remove_host()`/`scsi_remove_host()` using the correct host recovered from an lnode.
