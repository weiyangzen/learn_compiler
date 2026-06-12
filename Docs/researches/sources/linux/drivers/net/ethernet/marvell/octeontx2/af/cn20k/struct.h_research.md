# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/cn20k/struct.h

## Purpose
This header defines CN20K-specific RVU interrupt vector enums and hardware context bitfield layouts for NIX send/completion/receive queues and NPA aura/pool contexts. These structures are used by mailbox AQ messages and AF hardware context programming.

## Important APIs and Data Structures
- `enum rvu_mbox_pf_int_vec_e` extends PF mailbox interrupt vector IDs for CN20K.
- `enum rvu_af_cn20k_int_vec_e` defines AF interrupt vectors for poison, PF FLR, PF mailbox/error events, general events, and PFAF/PFAF1 mailbox interrupts.
- `struct nix_cn20k_sq_ctx_s`, `struct nix_cn20k_cq_ctx_s`, and `struct nix_cn20k_rq_ctx_s` define 128-byte NIX SQ/CQ/RQ context layouts using bitfields that match hardware words.
- `struct npa_cn20k_aura_s` and `struct npa_cn20k_pool_s` define 128-byte NPA aura and pool context layouts.
- `NIX_MAX_CTX_SIZE` is set to 128, and static assertions enforce expected structure size for most contexts.

## Control Flow
This file contains no executable control flow. AQ request/response structs in `mbox.h` embed these CN20K context structures so PF/VF mailbox clients can ask AF to initialize, read, or write hardware contexts. AF-side AQ handlers are expected to copy/mask these bitfields into admin queue commands.

## Dependencies
The file depends on kernel fixed-width types and `static_assert` support. It is included by `mbox.h`, which uses these CN20K layouts in `npa_cn20k_aq_enq_req/rsp` and `nix_cn20k_aq_enq_req/rsp`.

## Integration Points
CN20K NPA and NIX mailbox IDs in `mbox.h` use these structs as payloads. Driver code outside this subset must ensure the bitfield ordering matches compiler endianness and hardware documentation. The interrupt vectors are consumed by CN20K interrupt setup code outside this file.

## Risks
- C bitfield layout is compiler and endian sensitive; this file assumes the kernel/compiler ABI used by the driver matches the hardware layout.
- One static assertion after `struct nix_cn20k_cq_ctx_s` checks `sizeof(struct nix_cn20k_sq_ctx_s)` again rather than the CQ struct, so a CQ size regression may not be caught by that assertion.
- The structs are hardware ABI definitions; changing field widths, order, or padding can break admin queue context programming.
- Some fields use `uint64_t` while most use `u64`, which is likely equivalent in-kernel but less stylistically consistent.

## Test/Build Signals
Compile-time static assertions are the main local signal. Runtime signals include successful CN20K NIX/NPA AQ enqueue operations, queue bring-up, packet RX/TX, backpressure, interrupt delivery, and correct stats/threshold behavior when these context structures are written and read back.
