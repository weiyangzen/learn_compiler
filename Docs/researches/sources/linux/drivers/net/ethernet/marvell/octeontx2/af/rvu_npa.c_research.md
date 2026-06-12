# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu_npa.c

## Purpose

`rvu_npa.c` implements the Admin Function control plane for the NPA block, the hardware allocator used by OcteonTX2/CN10K networking. It allocates NPA logical functions, provisions aura and pool context memory, sends aura/pool operations through the NPA admin queue, disables contexts during teardown, initializes block-level AQ and cache behavior, and provides an NDC cacheline-unlock workaround for hardware errata. Like the companion NIX AF code, this file translates PF/VF mailbox requests into privileged hardware configuration.

## Important APIs and Data Structures

The central mailbox-facing APIs are `rvu_mbox_handler_npa_lf_alloc()`, `rvu_mbox_handler_npa_lf_free()`, `rvu_mbox_handler_npa_aq_enq()`, and `rvu_mbox_handler_npa_hwctx_disable()`. Initialization and cleanup use `rvu_npa_init()`, `rvu_npa_freemem()`, and `rvu_npa_lf_teardown()`.

Admin queue operations use `struct npa_aq_enq_req`, `struct npa_aq_enq_rsp`, `struct npa_aq_inst_s`, `struct npa_aq_res_s`, `struct npa_aura_s`, and `struct npa_pool_s`. The per-PF/VF state lives in `struct rvu_pfvf`, especially `npalf`, `aura_ctx`, `pool_ctx`, `npa_qints_ctx`, `aura_bmap`, and `pool_bmap`. `struct admin_queue` is shared through `struct rvu_block->aq` and protected by `aq->lock`.

The file also exposes `rvu_ndc_fix_locked_cacheline()`, which scans NDC metadata banks and clears invalid-but-locked cachelines after AQ lock/context fault conditions. This helper is used here for NPA and by NIX code for NIX NDC blocks.

## Control Flow

Block initialization starts at `rvu_npa_init()`. It resolves the NPA block address and calls `npa_aq_init()`, which programs AQ endianness, configures NDC caching through `npa_aq_ndc_config()`, sets CN10K batch DMA cache lines when applicable, allocates admin queue instruction/result memory with enough space for result plus context and mask payloads, and writes `NPA_AF_AQ_CFG` and `NPA_AF_AQ_BASE`.

LF allocation is handled by `rvu_mbox_handler_npa_lf_alloc()`. It validates aura size and pool count, clamps the way mask, verifies an attached NPALF, resets the LF, reads context-size constants, allocates aura, pool, and qint context memory with `qmem_alloc()`, allocates aura and pool enabled bitmaps, writes LF context base/configuration registers, enables context caching, and returns stack page, qint, and CN10K cache-line capabilities in the response. On allocation failure it calls `npa_ctx_free()` and returns `-ENOMEM`.

AQ enqueue flow starts at `rvu_mbox_handler_npa_aq_enq()`, optionally followed by context lockdown when `CONFIG_NDC_DIS_DYNAMIC_CACHING` is set. `rvu_npa_aq_enq_inst()` validates aura index, LF attachment, AQ initialization, and LF id, builds a single AQ instruction, serializes access with `aq->lock`, zeroes result memory, places context at `RES + 128` and mask at `RES + 256`, translates aura `pool_addr` indexes into pool context IOVA addresses for INIT operations, submits the AQ instruction, updates aura/pool enabled bitmaps, and copies read contexts into the mailbox response. Unsupported operations or invalid pool indexes return NPA mailbox error codes.

The low-level `npa_aq_enqueue_wait()` appends the instruction at the hardware AQ head pointer, clears the shared result, issues a write memory barrier, rings the AQ doorbell, and polls the result completion code. Non-good completions return busy-style errors; context fault, lock error, or poison completion also tries `rvu_ndc_fix_locked_cacheline()` on the NPA NDC block.

Context disable is done by `npa_lf_hwctx_disable()`, which builds a WRITE request clearing `ena` for every aura or pool currently marked active in the PF/VF bitmap. Aura disable also clears `bp_ena`. This is used both by the mailbox handler and by `rvu_npa_lf_teardown()`.

LF free through `rvu_mbox_handler_npa_lf_free()` verifies ownership, resets the LF, and frees context memory/bitmaps. Teardown via `rvu_npa_lf_teardown()` first disables all pool contexts, then aura contexts, then frees memory. Block cleanup through `rvu_npa_freemem()` frees the admin queue.

The NDC workaround `rvu_ndc_fix_locked_cacheline()` disables CAM read interval scanning, polls busy bits to quiesce, reads NDC bank and line counts, and scans every metadata line. If a line is not valid but has the lock bit set, it writes the lock bit clear. CN20K bypasses this because NDC is not applicable there.

## Dependencies

This file depends on `rvu_struct.h`, `rvu_reg.h`, and `rvu.h` for hardware structures, register offsets, mailbox types, qmem/admin-queue helpers, PF/VF lookup, LF reset, block lookup, register IO, and polling. It uses Linux helpers from `linux/bitfield.h`, `linux/module.h`, and `linux/pci.h`, plus kernel primitives such as spinlocks, memory barriers, `kcalloc()`, `kfree()`, `memcpy()`, and `memset()`.

It depends on NPA constants and register fields such as `NPA_AF_AQ_STATUS`, `NPA_AF_AQ_DOOR`, `NPA_AF_CONST`, `NPA_AF_CONST1`, `NPA_AF_LFX_AURAS_CFG`, `NPA_AF_LFX_LOC_AURAS_BASE`, `NPA_AF_LFX_QINTS_CFG`, `NPA_AF_BATCH_CTL`, and NDC registers including `NDC_AF_CAMS_RD_INTERVAL`, `NDC_AF_CONST`, and `NDC_AF_BANKX_LINEX_METADATA()`.

## Integration Points

The NPA mailbox handlers are consumed by PF/VF drivers that need allocator auras and pools before configuring NIX receive queues and send queues. NIX LF allocation can validate NPA PF_FUNC mappings, and NIX SQs later point to NPA pools/aura-backed buffers, so correct NPA setup is a prerequisite for normal network traffic.

`rvu_npa_aq_enq_inst()` is the privileged gateway for aura/pool INIT, WRITE, READ, LOCK, and UNLOCK operations. The file maintains software enabled bitmaps so teardown can disable only contexts that are believed active. `rvu_ndc_fix_locked_cacheline()` is also an integration point for other AF code that needs to recover from NDC locked-cacheline errata.

## Risks

AQ result memory is shared for the block and only one instruction is supported at a time, so holding `aq->lock` across context/mask setup, submission, bitmap updates, and read response copy is critical. Any future change that releases the lock earlier or supports multiple outstanding entries must redesign result-buffer ownership.

The aura INIT path rewrites `req->aura.pool_addr` from a pool index into an IOVA. Because it mutates the request object, callers should not assume the original index survives a successful INIT. The pool index validation checks against `pfvf->pool_ctx->qsize`; this relies on pool context allocation having already succeeded.

Bitmap allocation uses `kcalloc(count, sizeof(long), GFP_KERNEL)` for aura and pool state. The code treats these allocations as bitmaps indexed by aura/pool id, which allocates more bytes than a minimal bitmap but is safe for size; maintainers should preserve enough storage if changing allocation style.

Error reporting mixes Linux negative errors and NPA-specific mailbox errors. Allocation failure returns `-ENOMEM`, while validation failures return NPA AF error constants. AQ hardware completion failures are collapsed to `-EBUSY`, with a TODO noting richer error mapping is absent.

The NDC recovery routine writes global NDC metadata and temporarily disables CAM read interval enable. It is skipped on CN20K, but on older hardware it should be treated as a heavyweight errata recovery path, not a normal fast path.

## Test and Build Signals

Build signals should cover both little- and big-endian AQ configuration branches, CN10K-or-newer batch-control handling, CN20K NDC bypass, and `CONFIG_NDC_DIS_DYNAMIC_CACHING` enabled and disabled. Compile-time type/layout compatibility between NPA AQ request, context, and mask structures is important because the file copies whole hardware context structures into fixed result-memory offsets.

Runtime tests should cover NPA init/free, LF allocation with valid and invalid aura sizes, zero pools, way-mask clamping, allocation failure cleanup, AQ INIT/WRITE/READ for both aura and pool contexts, pool-index-to-IOVA translation, enabled-bitmap updates on INIT and WRITE, context disable for active pools and auras, LF free, and teardown. Fault-injection or hardware-error tests should exercise AQ timeout, non-good completion codes, NDC locked-cacheline recovery, and LF reset failures.
