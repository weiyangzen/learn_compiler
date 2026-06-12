# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu_cpt.c

## Purpose

`rvu_cpt.c` implements the RVU Admin Function support for CPT hardware blocks. CPT is the crypto/security offload block used by OcteonTX2/CN10K/CN20K style RVU devices. This file owns CPT AF interrupt registration, CPT LF allocation/free mailbox handlers, controlled CPT register access for the CPT PF/VFs, inline IPsec CPT LF configuration, status collection, RXC timing configuration, LF teardown, context cache flushing, and CPT-specific initialization.

The code supports both legacy OcteonTX2 style CPT interrupt layouts and newer non-OTX2 hardware where the number of fault vectors depends on the number of engines.

## Important APIs and Data Structures

- `rvu_cpt_init(struct rvu *rvu)` discovers the CPT PF number, enables `hw->cap.cpt_rxc` for supported non-OTX2 parts, programs the default RXC ICB count when applicable, and initializes `rvu->cpt_intr_lock`.
- `rvu_cpt_register_interrupts()` and `rvu_cpt_unregister_interrupts()` register or remove CPT AF interrupts for `BLKADDR_CPT0` and `BLKADDR_CPT1`.
- `rvu_mbox_handler_cpt_lf_alloc()` programs allocated CPT LFs with engine group masks, priority enable, optional context initial fetch length, and NIX/SSO PF_FUNC mappings.
- `rvu_mbox_handler_cpt_lf_free()` tears down and resets all CPT LFs assigned to a requester across CPT0 and CPT1.
- `rvu_mbox_handler_cpt_inline_ipsec_cfg()` enables or disables inbound or outbound inline IPsec mode on a selected CPT LF.
- `rvu_mbox_handler_cpt_rd_wr_register()` exposes a restricted CPT register read/write service to the CPT PF and CPT VFs.
- `rvu_mbox_handler_cpt_sts()` returns CPT engine, instruction, read, active-cycle, diagnostic, and newer context/RXC counters.
- `rvu_mbox_handler_cpt_rxc_time_cfg()` programs RXC active/zombie thresholds and limits.
- `rvu_mbox_handler_cpt_ctx_cache_sync()` calls `rvu_cpt_ctx_flush()` for the caller's PF_FUNC.
- `rvu_mbox_handler_cpt_lf_reset()` resets one CPT LF while preserving `CPT_AF_LFX_CTL` and `CPT_AF_LFX_CTL2`.
- `rvu_mbox_handler_cpt_flt_eng_info()` reports and optionally clears CPT faulted/recovered engine bitmaps.
- The main shared state is in `struct rvu`, `struct rvu_hwinfo`, and `struct rvu_block`; this file uses `block->cpt_flt_eng_map[]`, `block->cpt_rcvrd_eng_map[]`, `block->lf`, `block->fn_map`, `rvu->cpt_pf_num`, and `rvu->cpt_intr_lock`.

## Control Flow

Initialization starts in `rvu_cpt_init()`, which locates the CPT PF by scanning PCI devices for CPT PF device IDs and sets hardware capability flags. Later, `rvu_cpt_register_interrupts()` calls `cpt_register_interrupts()` for CPT0 and CPT1. Each block reads `CPT_PRIV_AF_INT_CFG` to find the MSI-X offset, chooses the OTX2 or non-OTX2 interrupt layout, registers fault/RVU/RAS handlers, and enables the corresponding W1S interrupt masks.

Fault interrupt handling enters `cpt_af_flt_intr_handler()`. It reads the vector's fault register, iterates set bits, maps each bit to an engine number, disables and re-enables the faulted engine while preserving the engine group, updates fault and recovered bitmaps under `cpt_intr_lock`, clears the interrupt register, and returns `IRQ_HANDLED`. RVU and RAS handlers only log and clear their interrupt registers.

LF allocation validates the requested CPT block, engine group mask, local LF count, and optional NIX/SSO mappings. It then iterates every LF slot assigned to the PF_FUNC, translates slot to global CPT LF, writes `CPT_AF_LFX_CTL`, and updates `CPT_AF_LFX_CTL2` mappings. Freeing reverses the active state by calling `rvu_cpt_lf_teardown()` and `rvu_lf_reset()` for every assigned LF.

Inline IPsec configuration first translates the requested logical slot to a CPT block and actual slot. Inbound mode rejects enabling when outbound is already active on the same LF, validates SSO mapping, sets bit 9, selects NIX based on CPT block, optionally sets SSO override, and programs X2P link configuration on newer hardware. Outbound mode rejects simultaneous inbound mode, validates NIX mapping, sets bit 16, stores NIX PF_FUNC, derives the NIX block, and updates the NIX selector.

Context flushing is CN10K-style only. `rvu_cpt_ctx_flush()` maps the caller's NIX block to the matching CPT block, submits a dummy CPT instruction through the CPT PF mailbox to drain inline inbound packet flow, tears down RXC state, selects BAR2 aliasing for the caller PF_FUNC, scans the CPT context CAM, and writes `CPT_LF_CTX_FLUSH` for matching entries.

## Dependencies

This file depends on RVU core helpers and data structures from `rvu.h`, register definitions from `rvu_reg.h`, hardware structure layouts from `rvu_struct.h`, and mailbox definitions from `mbox.h`. It uses Linux PCI, interrupt, DMA, locking, and delay APIs. Important external helpers include `rvu_read64()`, `rvu_write64()`, `rvu_bar2_sel_write64()`, `is_block_implemented()`, `is_rvu_otx2()`, `is_cn10ka_a0()`, `is_cn10ka_a1()`, `is_cn10kb()`, `rvu_get_blkaddr()`, `rvu_get_blkaddr_from_slot()`, `rvu_get_lf()`, `rvu_get_rsrc_mapcount()`, `rvu_get_pfvf()`, `rvu_lf_reset()`, `is_pffunc_map_valid()`, and the AF-to-PF mailbox helpers.

## Integration Points

The mailbox handlers are invoked by the RVU AF mailbox dispatch path for CPT requests from the CPT PF/VFs or other RVU functions. LF allocation and teardown integrate with the common RVU resource allocator through `struct rvu_block`, local-to-global LF translation, and PF/VF resource maps. Inline IPsec integrates CPT with NIX and SSO PF_FUNC mappings and uses NIX CPT credit registers during context flush. Interrupt registration integrates with the global `rvu->irq_allocated[]` and `rvu->irq_name[]` arrays. Debug and operational status is shared with `rvu_debugfs.c` through CPT registers and the fault/recovery maps exposed by the fault-engine-info mailbox path.

## Risks

- Access control is intentionally narrow for raw register access, but any expansion of `validate_and_update_reg_offset()` would expose privileged CPT AF registers to PF/VF callers.
- `rvu_mbox_handler_cpt_lf_reset()` returns `0` even if `rvu_lf_reset()` fails after logging the error, so callers cannot rely on the return value for reset success.
- Fault recovery toggles engines in interrupt context and records recovery based on a small status check; incomplete engine recovery may require consumers to inspect `cpt_rcvrd_eng_map[]`.
- The non-OTX2 fault-vector code derives vector count from CPT0 constants via `cpt_max_engines_get()`, so assumptions about CPT1 symmetry matter.
- Poll loops for pending instructions, inflight counts, RXC active/zombie state, and dummy CPT instruction completion use hard loop counters; timeout paths warn but often continue.
- Context flush depends on mailbox communication with the CPT PF and DMA mapping of a temporary result buffer. A CPT PF communication failure can stop flush progress.
- Several paths require consistent BAR2 alias selection protected by locks. New users must preserve locking around alias register updates.

## Test and Build Signals

This file is compiled only as part of the Marvell OcteonTX2 RVU AF driver build. Useful build signals are successful compilation of CPT register macros, mailbox structure definitions, and hardware capability conditionals across OTX2, CN10K, and CN20K configurations. Runtime signals include successful CPT AF IRQ registration, no warnings about missing CPT interrupt vector offsets, correct CPT LF allocation/free mailbox responses, debugfs-visible CPT engine/LF state, valid `cpt_sts` responses, and fault interrupt logs that correspond to `cpt_flt_eng_info` bitmaps. Hardware-oriented validation should cover both CPT0 and CPT1, OTX2 two-fault-vector behavior, non-OTX2 variable fault-vector behavior, inline inbound/outbound mutual exclusion, and context flush on RXC-capable parts.
