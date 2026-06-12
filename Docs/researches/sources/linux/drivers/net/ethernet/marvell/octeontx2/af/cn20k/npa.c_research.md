# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/cn20k/npa.c

## Purpose
Provides the CN20K mailbox handler wrapper for NPA admin-queue enqueue requests.

## Important APIs/Data Structures
- `rvu_mbox_handler_npa_cn20k_aq_enq()` accepts `struct npa_cn20k_aq_enq_req` and `struct npa_cn20k_aq_enq_rsp`.
- The handler casts to generic `struct npa_aq_enq_req` and `struct npa_aq_enq_rsp` and calls `rvu_npa_aq_enq_inst()`.
- The handler is exported with `EXPORT_SYMBOL()`.

## Control Flow
CN20K NPA AQ mailbox messages enter this wrapper and are forwarded directly to the generic NPA AQ implementation. The return value is propagated without additional local processing.

## Dependencies
Includes Linux module/PCI headers, CN20K `struct.h`, and generic `../rvu.h`. Depends on generic NPA AQ enqueue implementation and symbol export infrastructure.

## Integration Points
Linked into the AF object by `af/Makefile`, this wrapper lets mailbox dispatch expose CN20K-specific NPA request/response types while sharing the existing NPA AQ execution path.

## Risks
- The cast-based adapter requires compatible generic and CN20K request/response layouts for all fields used by the generic helper.
- No local chip gating or validation exists, so dispatch tables must route only appropriate messages here.

## Test/Build Signals
Compile/link success and exported symbol resolution are build signals. Runtime signals include successful CN20K NPA aura/pool context admin operations and correct debugfs context dumps after AQ reads.
