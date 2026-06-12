# Research: sources/linux/drivers/scsi/mpt3sas/mpt3sas_warpdrive.c

## Purpose
Implements WarpDrive direct I/O support for MPT3SAS RAID0 volumes. It determines whether direct I/O is safe for a RAID volume and, when possible, rewrites eligible read/write SCSI I/O from the virtual volume to the correct physical disk and physical LBA.

## Important APIs/Data Structures
Public APIs are `mpt3sas_get_num_volumes`, `mpt3sas_init_warpdrive_properties`, and `mpt3sas_setup_direct_io`. Important state lives in `struct _raid_device`, including `direct_io_enabled`, `pd_handle`, `num_pds`, `volume_type`, `stripe_exponent`, `block_exponent`, `max_lba`, `stripe_sz`, and `block_sz`. Command routing uses `Mpi25SCSIIORequest_t`, `struct scsi_cmnd`, and `struct scsiio_tracker`.

## Control Flow
Initialization first rejects non-WarpDrive adapters, globally exposed physical disks, multiple volumes, missing physical disks, excessive member count, unsupported member LBAs, and non-RAID0 volumes. It reads RAID volume and physical disk config pages to cache member handles, stripe size, block size, and max LBA, then enables `direct_io_enabled`. I/O setup accepts only READ/WRITE 10 or 16 commands, extracts the virtual LBA, ensures the request is inside the volume and within one stripe, computes the RAID0 column and physical LBA, rewrites the MPI request device handle/CDB LBA, and marks the tracker as direct I/O.

## Dependencies
Depends on mpt3sas config helpers for RAID volume and physical disk pages, Linux SCSI command helpers, unaligned big-endian accessors, and sector arithmetic. It uses controller flags such as `is_warpdrive` and `mfg_pg10_hide_flag`.

## Integration Points
Called when RAID devices are discovered or updated to cache direct-I/O properties, and later from the SCSI I/O build path before submission to firmware. `_warpdrive_disable_ddio` updates all known RAID device objects when global conditions make direct I/O unsafe.

## Risks
Direct I/O is valid only for a narrow RAID0 geometry; wrong stripe/block exponent derivation or stale physical disk handles could send I/O to the wrong member. Requests crossing stripe boundaries intentionally fall back to normal volume I/O. The code rejects member max LBAs wider than 32 bits, limiting supported devices. Multiple-volume detection disables direct I/O globally.

## Test/Build Signals
Build requires MPI RAID config structures and SCSI command helpers. Runtime tests should cover single RAID0 volume enablement, multiple volume disablement, exposed-disk disablement, non-RAID0 rejection, stripe-crossing fallback, READ/WRITE 10 and 16 LBA rewrite correctness, and `direct_io` tracker marking.
