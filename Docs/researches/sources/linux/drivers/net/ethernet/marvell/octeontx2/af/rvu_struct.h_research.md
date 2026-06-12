# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu_struct.h

## Purpose

This header defines hardware-facing context structures, admin queue instruction/result formats, block identifiers, interrupt vectors, and enum values used by the RVU AF driver to program NPA and NIX resources. It is the layout contract for packed hardware contexts such as auras, pools, receive queues, send queues, completion queues, RSS entries, multicast entries, bandwidth profiles, LSO formats, and flow-key algorithms.

## Important APIs/Data Structures

- `enum rvu_block_addr_e` and `enum rvu_block_type_e` identify hardware block addresses and block classes.
- Interrupt vector enums cover RVU AF, PF, NPA AF, NIX AF, and CPT-related vectors.
- NPA structures include `struct npa_aq_inst_s`, `struct npa_aq_res_s`, `struct npa_aura_s`, and `struct npa_pool_s`.
- NIX structures include `struct nix_aq_inst_s`, `struct nix_aq_res_s`, `struct nix_cq_ctx_s`, `struct nix_rq_ctx_s`, `struct nix_sq_ctx_s`, CN10K-specific RQ/SQ contexts, RSS entries, multicast entries, bandwidth profiles, LSO formats, and RX flow-key algorithms.
- Enums such as `npa_aq_ctype`, `nix_aq_ctype`, `nix_aq_instop`, `nix_band_prof_layers`, `nix_lsoalg`, `nix_txlayer`, and LF stat enums define values written into admin queue messages and contexts.
- `static_assert(sizeof(...) == NIX_MAX_CTX_SIZE)` guards several context layouts against accidental ABI drift.

## Control Flow

The file has no runtime control flow. Its structures are filled by AF and NIC mailbox handlers before admin queue operations. The hardware then consumes these memory images according to the exact bitfield layout. Initialization paths set `ctype`, `op`, and context fields; read/stat paths interpret counters and status fields from returned context memory.

## Dependencies

- Depends on Linux integer types and bit helpers through surrounding includes.
- Used together with `rvu_reg.h`, because register programming points hardware to these contexts and rings.
- Shared conceptually with NIC code under `octeontx2/nic`, which sends mailbox requests that AF turns into these hardware contexts.

## Integration Points

- NPA aura/pool initialization in NIC and AF paths relies on `npa_aura_s` and `npa_pool_s`.
- NIX queue setup uses `nix_rq_ctx_s`, `nix_sq_ctx_s`, and CN10K variants to configure queue behavior, stats, SQB auras, CQ links, and policer fields.
- Ingress policer code writes `struct nix_bandprof_s` fields through CN10K admin queue requests.
- LSO and RSS setup use `struct nix_lso_format`, `struct nix_rx_flowkey_alg`, and `struct nix_rsse_s`.

## Risks

- C bitfield layout is compiler- and endianness-sensitive; this file assumes the kernel/toolchain layout matches the hardware ABI expected by the platform.
- Any field width or ordering change can corrupt hardware context programming even if C compilation succeeds.
- CN10K-specific context structures differ from base NIX structures; using the wrong admin queue message for a silicon generation can write incompatible fields.
- The header contains many reserved fields that must remain untouched or zeroed by callers.

## Test/Build Signals

- Build signal: `static_assert` failures catch context-size changes at compile time.
- Runtime signal: successful NPA/NIX LF allocation, queue initialization, traffic, RSS, LSO, and policer operation indicate the programmed contexts match hardware expectations.
- Failure signal: AQ completion errors such as context fault, lock error, SQB allocation failure, or unexpected queue counters often trace back to bad context initialization.
