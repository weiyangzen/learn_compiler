# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/cn10k.c

## Purpose

This file provides CN10K-specific NIC hardware operations for LMTST send flushing, SQ admin queue initialization, receive-buffer pool refilling, and ingress policer management. It selects between legacy OTX2 operations and CN10K LMTST-capable operations based on hardware capability flags.

## Important APIs/Data Structures

- `otx2_hw_ops` and `cn10k_hw_ops` are `struct dev_hw_ops` tables selected by `otx2_init_hw_ops()`.
- `cn10k_lmtst_init()` allocates per-CPU LMT metadata and a dynamic LMT region through an AF mailbox request.
- `cn10k_sq_aq_init()` fills a `nix_cn10k_aq_enq_req` SQ context.
- `cn10k_refill_pool_ptrs()` batches aura free-pointer writes with `__cn10k_aura_freeptr()`.
- `cn10k_sqe_flush()` copies an SQE into the per-CPU LMT line and flushes it with `cn10k_lmt_flush()`.
- Policer helpers allocate/free NIX bandwidth profiles, map them to RQs, and calculate mantissa/exponent/rdiv values for rate and burst settings.

## Control Flow

Initialization calls `otx2_init_hw_ops()`, which chooses base operations unless `CN10K_LMTST` is set. If CN10K LMTST is active, `cn10k_lmtst_init()` asks AF to set up the LMTST table, allocates DMA memory for local LMT lines, and records per-CPU LMT addresses/IDs. Send flow later calls `cn10k_sqe_flush()`, which writes an SQE into the current CPU's LMT line, uses a write barrier, flushes to the SQ I/O address, and advances the SQ head.

Ingress policer flow allocates a leaf bandwidth profile, programs rate/burst fields through a CN10K NIX AQ write, and maps each receive queue to the profile. Cleanup unmaps every RQ and frees the profile. `cn10k_free_all_ipolicers()` can request that AF free all allocated bandwidth profiles on non-OTX2 devices.

## Dependencies

- Includes `cn10k.h`, `otx2_reg.h`, and `otx2_struct.h`.
- Uses mailbox allocation/synchronization, qmem allocation, NPA aura operations, NIX AQ context structures, and hardware capability flags from `struct otx2_nic`.
- Depends on kernel CPU iteration, DMA barriers, mutexes, and integer math helpers such as `ilog2()` and `rounddown_pow_of_two()`.

## Integration Points

- `otx2_common.c` calls through `pfvf->hw_ops` for SQ, aura, pool, refill, and flush behavior.
- TC/qdisc code can use the policer helpers for matchall ingress rate limiting.
- LMTST setup integrates with AF through the `lmtst_tbl_setup` mailbox message.
- CN20K reuses CN10K LMT flush and refill helpers in its own hardware ops table.

## Risks

- `cn10k_lmtst_init()` allocates per-CPU storage but does not check `alloc_percpu()` before use in the visible path.
- LMTST flush code depends on CPU-local state; migration or missing per-CPU initialization would corrupt sends.
- Policer math uses scaled integer arithmetic and clamps exponents; edge rates or bursts can map to approximate hardware values.
- Some policer helper callers must hold `pfvf->mbox.lock`; mixing locked and unlocked helpers incorrectly can race mailbox access.
- `cn10k_refill_pool_ptrs()` uses a local burst array with index starting at one, so pointer count handling must stay aligned with `__cn10k_aura_freeptr()` expectations.

## Test/Build Signals

- Build signal: `cn10k.o` is part of the PF object and exports `otx2_init_hw_ops()` and `cn10k_lmtst_init()`.
- Runtime signal: CN10K devices set LMTST ops, traffic transmits through LMT flushes, receive pools refill, and ingress policing applies to all RQs.
- Failure signal: SQ stalls, CQ overflow warnings, AF mailbox AQ failures, or rate limits that do not match configured values point to this file's paths.
