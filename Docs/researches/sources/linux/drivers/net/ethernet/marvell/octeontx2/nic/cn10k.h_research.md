# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/cn10k.h

## Purpose

This header declares CN10K-specific NIC helper functions and provides a small MTU-to-DWRR weight helper used by SQ initialization. It exposes LMTST, SQ, pool refill, and ingress policer operations to the rest of the NIC driver.

## Important APIs/Data Structures

- `mtu_to_dwrr_weight()` computes scheduler round-robin weight from `mtu / pfvf->hw.dwrr_mtu`, rounding up for partial units.
- Prototypes cover `cn10k_refill_pool_ptrs()`, `cn10k_sqe_flush()`, `cn10k_sq_aq_init()`, and `cn10k_lmtst_init()`.
- Ingress policer prototypes include allocation/free of matchall and leaf profiles, profile rate programming, and RQ-to-policer map/unmap.
- `otx2_init_hw_ops()` is declared here because CN10K selection owns the base-vs-CN10K operation table decision.

## Control Flow

The header has no standalone runtime control flow. Its inline `mtu_to_dwrr_weight()` is executed by CN10K/CN20K SQ initialization to derive scheduling weights. The remaining declarations are used by PF probe/configuration paths and feature modules that call into `cn10k.c`.

## Dependencies

- Includes `otx2_common.h` for `struct otx2_nic`, queue types, and shared NIC definitions.
- Depends on CN10K implementation in `cn10k.c` being linked into the PF driver.
- CN20K code also includes this header to reuse DWRR, LMTST, and refill helpers.

## Integration Points

- Hardware operation table setup uses `otx2_init_hw_ops()`.
- Queue setup paths call `cn10k_sq_aq_init()` and `mtu_to_dwrr_weight()`.
- TX hot path calls `cn10k_sqe_flush()` through `hw_ops`.
- TC or ethtool ingress policer paths call the policer management helpers.

## Risks

- `mtu_to_dwrr_weight()` divides by `pfvf->hw.dwrr_mtu`; callers must ensure that hardware info was populated and nonzero.
- Function declarations must stay synchronized with optional users and implementation signatures.
- This header has no CONFIG stubs for its functions because `cn10k.c` is part of the core PF object; moving it behind a Kconfig option would require interface changes.

## Test/Build Signals

- Build signal: PF objects including CN10K/CN20K code compile with these declarations and no prototype mismatches.
- Runtime signal: SQ contexts show expected DWRR weights after MTU changes and CN10K operation hooks are installed on capable hardware.
- Failure signal: division faults, wrong scheduler weights, or unresolved CN10K symbols indicate header/implementation or hardware-info problems.
