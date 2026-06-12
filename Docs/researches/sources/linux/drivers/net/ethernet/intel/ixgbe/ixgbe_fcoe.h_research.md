# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_fcoe.h

## Purpose

This header defines the ixgbe driver's Fibre Channel over Ethernet support state for Direct Data Placement. It provides the constants and private structures used to track FCoE DDP buffers, per-CPU DMA pools, XID capacity, traffic-class defaults, and target-mode state.

## Important APIs/Data Structures

- `IXGBE_RXDADV_FCSTAT_SHIFT` locates FCoE status bits inside advanced receive descriptor status.
- DDP buffer constants define the hardware-facing limits: `IXGBE_BUFFCNT_MAX`, `IXGBE_FCPTR_ALIGN`, `IXGBE_FCPTR_MAX`, `IXGBE_FCBUFF_*`, `IXGBE_FCBUFF_MIN`, `IXGBE_FCBUFF_MAX`, `IXGBE_FCOE_DDP_MAX`, and `IXGBE_FCOE_DDP_MAX_X550`.
- `IXGBE_FCOE_DEFTC` assigns default FCoE traffic class `3`.
- `IXGBE_FCERR_BADCRC` records a Fibre Channel CRC error bit.
- `__IXGBE_FCOE_TARGET` is the bit index used in `struct ixgbe_fcoe.mode` for target-mode behavior.
- `struct ixgbe_fcoe_ddp` tracks one DDP context: length, error status, scatterlist count and pointer, DMA address of the user descriptor page, user descriptor list pointer, and the DMA pool used for allocation.
- `struct ixgbe_fcoe_ddp_pool` stores a per-CPU DMA pool plus `noddp` and `noddp_ext_buff` counters.
- `struct ixgbe_fcoe` is the driver-level FCoE state: per-CPU DDP pools, reference count, lock, the fixed DDP table sized for X550 capacity, optional extra DDP buffer and DMA address, mode flags, and user priority.

## Control Flow

There is no executable control flow in this header. Runtime flow is implied by the data layout: driver code allocates or references `struct ixgbe_fcoe`, indexes the `ddp[]` table by hardware XID, maps scatterlists into `struct ixgbe_fcoe_ddp`, and uses the lock/refcount fields to protect shared DDP state.

## Dependencies

- Includes `<scsi/fc/fc_fs.h>` and `<scsi/fc/fc_fcoe.h>` for Fibre Channel and FCoE protocol definitions.
- Uses kernel types that must be available from the including ixgbe context, including `dma_addr_t`, `struct scatterlist`, `struct dma_pool`, `atomic_t`, `spinlock_t`, `__percpu`, and integer typedefs.
- The fixed DDP capacity depends on ixgbe hardware generation limits represented by `IXGBE_FCOE_DDP_MAX` and `IXGBE_FCOE_DDP_MAX_X550`.

## Integration Points

- The FCoE implementation can include this header to configure DDP table entries and per-CPU DMA pools.
- Queue setup code can consume `IXGBE_FCOE_DEFTC` or call into FCoE helpers that derive the FCoE traffic class.
- Receive-path code can use `IXGBE_RXDADV_FCSTAT_SHIFT` and `IXGBE_FCERR_BADCRC` to interpret descriptor status for FCoE frames.
- The driver-wide adapter state can embed or point to `struct ixgbe_fcoe` to coordinate FCoE setup, teardown, and DDP ownership.

## Risks

- The `ddp[]` array is sized for the largest X550 limit; code for older hardware must still enforce the smaller `IXGBE_FCOE_DDP_MAX` where applicable.
- DDP mappings combine scatterlists, DMA pools, and hardware XIDs. Incorrect lifetime handling can leave stale DMA addresses or descriptor-list pointers.
- `extra_ddp_buffer` and per-CPU pool accounting imply fallback paths when normal DDP setup fails; missed accounting would hide performance or resource failures.
- Locking is only declared here, so callers must consistently protect shared `ddp[]`, mode, and refcount transitions.

## Test/Build Signals

- Build signal: the header must compile under the FCoE-enabled ixgbe configuration and resolve SCSI/FCoE includes plus DMA/scatterlist types.
- Runtime signal: successful FCoE DDP setup should consume `struct ixgbe_fcoe_ddp` entries without exceeding XID or buffer-count limits.
- Error signal: `IXGBE_FCERR_BADCRC`, `noddp`, and `noddp_ext_buff` are the visible indicators for bad frames or failed DDP placement.
