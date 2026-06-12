# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/cn20k/nix.c

## Purpose
Provides the CN20K mailbox handler wrapper for NIX admin-queue enqueue requests.

## Important APIs/Data Structures
- `rvu_mbox_handler_nix_cn20k_aq_enq()` accepts CN20K request/response types: `struct nix_cn20k_aq_enq_req` and `struct nix_cn20k_aq_enq_rsp`.
- The implementation casts those types to generic `struct nix_aq_enq_req` and `struct nix_aq_enq_rsp` and calls `rvu_nix_aq_enq_inst()`.

## Control Flow
When a CN20K mailbox message requests a NIX AQ enqueue operation, the handler delegates immediately to the generic NIX AQ enqueue implementation with type-compatible casts. It returns the generic helper's status.

## Dependencies
Includes Linux module/PCI headers, CN20K `struct.h`, and generic `../rvu.h`. Depends on generic NIX AQ handler availability.

## Integration Points
The file is linked into `rvu_af.o` by the AF Makefile. Mailbox dispatch uses this handler for CN20K-specific NIX AQ request IDs, while reusing the common NIX AQ engine.

## Risks
- Correctness depends on CN20K AQ request/response layout being compatible with the generic structures for the fields consumed by `rvu_nix_aq_enq_inst()`.
- There is no local validation or chip check in this wrapper.

## Test/Build Signals
Build/link success confirms the handler and generic AQ symbols resolve. Runtime signals are successful CN20K NIX AQ mailbox operations, such as queue context reads/writes, without structure layout corruption.
