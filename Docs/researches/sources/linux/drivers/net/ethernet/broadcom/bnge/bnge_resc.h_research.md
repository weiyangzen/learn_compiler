# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_resc.h

## Purpose
`bnge_resc.h` declares BNGE hardware resource accounting structures and resource-management APIs. It defines the firmware resource inventory, requested ring bundle shape, IRQ table metadata, RSS/page sizing helper, and auxiliary/RoCE reservation constants.

## Important APIs/Data Structures
- `struct bnge_hw_resc` stores minimum, maximum, and reserved counts for RSS contexts, completion rings, TX/RX rings, hardware ring groups, L2 contexts, VNICs, stat contexts, notification queues, IRQs, and flow resources.
- `struct bnge_hw_rings` is the compact requested/granted resource bundle used for TX, RX, group, NQ, completion, stat, VNIC, and RSS context counts.
- `struct bnge_irq` tracks Linux IRQ handler, vector, requested state, affinity mask, and generated IRQ name.
- Public APIs include ring reservation/fixing, IRQ allocation/free, default netdev/aux config init and cleanup, RSS indirection size calculation, RSS context count calculation, and auxiliary resource sufficiency checks.
- `bnge_adjust_pow_two()` rounds block counts to a hardware-friendly power-of-two-ish page/block count.

## Control Flow
This header only executes the inline `bnge_adjust_pow_two()` helper. That helper converts total entries and entries-per-block into at least two blocks for zero/one-block cases, or rounds up to a power of two for larger non-power-of-two counts. Resource control flow is implemented in `bnge_resc.c`.

## Dependencies
- Includes `bnge_netdev.h` for netdev and ring constants and `bnge_rmem.h` for page sizing.
- Requires Linux IRQ, cpumask, and netdevice types through included headers.
- Uses helpers such as `is_power_of_2()` and `roundup_pow_of_two()` through kernel headers included by users.

## Integration Points
- `bnge_resc.c` owns the implementations and writes `struct bnge_hw_resc` in `struct bnge_dev`.
- `bnge_netdev.c` consumes `struct bnge_irq` when requesting/freeing IRQs and naming MSI-X vectors.
- `bnge_hwrm_lib.c` fills resource qcaps and qcfg outputs into `bnge_hw_resc` and consumes `bnge_hw_rings` for reservation commands.
- `bnge_rmem.c` and netdev ring sizing rely on `bnge_adjust_pow_two()` for page-table/ring block sizing.

## Risks
- Resource structure fields must match firmware response semantics; confusing `max_irqs`, `max_nqs`, `resv_irqs`, and completion rings can lead to over-allocation.
- `bnge_adjust_pow_two()` deliberately returns two blocks for zero or one calculated block; callers must expect extra capacity rather than exact minimum allocation.
- IRQ name sizing depends on `IFNAMSIZ + BNGE_IRQ_NAME_EXTRA`; changes to name format could truncate names.
- Auxiliary constants reserve minimum RoCE resources; changing them affects L2 resource availability.

## Test/Build Signals
- Build verifies resource structures are visible anywhere `struct bnge_dev` uses them.
- Resource tests should compare firmware qcaps/qcfg values with final ring counts and IRQ table sizes.
- Ring sizing tests should validate `bnge_adjust_pow_two()` results for boundary values around descriptor-count multiples.
- Runtime regressions appear as failed IRQ allocation, impossible ring reservations, wrong RSS table size, or queue setup failures.
