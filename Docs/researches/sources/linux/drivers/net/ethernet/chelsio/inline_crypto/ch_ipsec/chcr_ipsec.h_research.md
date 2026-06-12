# Research: sources/linux/drivers/net/ethernet/chelsio/inline_crypto/ch_ipsec/chcr_ipsec.h

## Purpose

`chcr_ipsec.h` defines the private interface and data structures for the Chelsio inline IPsec offload module. It gathers the required Chelsio hardware, ULD, and crypto headers, declares module identity strings, and describes the work-request, AAD/IV, ULD context, and Security Association storage formats used by `chcr_ipsec.c`.

## Important APIs and Data Structures

- Module identity macros are `CHIPSEC_DRV_MODULE_NAME`, `CHIPSEC_DRV_VERSION`, and `CHIPSEC_DRV_DESC`.
- `struct ipsec_uld_ctx` stores a list node and a copy of `struct cxgb4_lld_info` for each cxgb4 device registered with the IPsec ULD.
- `struct chcr_ipsec_req` lays out the Chelsio transmit crypto request body: `ulp_txpkt`, immediate-data subcommand, `cpl_tx_sec_pdu`, and key context.
- `struct chcr_ipsec_wr` prepends `struct fw_ulptx_wr` to `struct chcr_ipsec_req`, matching the hardware work request emitted on TX.
- `ESN_IV_INSERT_OFFSET` and `struct chcr_ipsec_aadiv` define the synthetic SPI/sequence/IV block used for Extended Sequence Number handling.
- `struct ipsec_sa_entry` stores Chelsio-specific SA state: HMAC control, ESN flag, encryption key length, key-context length, auth tag size, key-context header, salt, and key/GHASH material.

## Control Flow

The header itself is declarative. `chcr_ipsec.c` allocates `struct ipsec_sa_entry` during XFRM state add, fills key/auth/ESN fields, stores the pointer in the XFRM offload handle, then reads it during TX work-request construction. `struct chcr_ipsec_wr` and `struct chcr_ipsec_req` determine the memory layout copied into Chelsio TX descriptors. `struct ipsec_uld_ctx` instances are linked into the module's active-device list during cxgb4 ULD state changes.

## Dependencies

The header includes Chelsio Ethernet and crypto headers: `t4_hw.h`, `cxgb4.h`, `t4_msg.h`, `cxgb4_uld.h`, `chcr_core.h`, `chcr_algo.h`, and `chcr_crypto.h`. It depends on AES key-size constants, Chelsio key-context definitions, firmware WR/CPL structures, and cxgb4 ULD types.

## Integration Points

- Included by `chcr_ipsec.c` as the private structure definition source.
- Ties IPsec offload to cxgb4 ULD registration through `struct ipsec_uld_ctx`.
- Ties XFRM SA state to Chelsio hardware request generation through `struct ipsec_sa_entry`.
- Reuses Chelsio crypto key-context and CPL structures shared with other Chelsio crypto drivers.

## Risks

- Work-request structure layout must match hardware expectations; padding or field-order changes can corrupt descriptors.
- `struct ipsec_sa_entry.key` is sized for key plus GHASH material using Chelsio assumptions; algorithm expansion would require careful resizing.
- The header imports broad Chelsio internals, so changes in shared cxgb4 or crypto headers can affect this module.
- ESN constants are baked into transmit offset calculations in `chcr_ipsec.c`; any format change must update both files.

## Test and Build Signals

Build signals include successful compilation of `chcr_ipsec.c` with these structures and no size/layout errors from Chelsio macros. Runtime signals include valid key context construction, correct ESN AAD/IV insertion, and successful hardware processing of `chcr_ipsec_wr` descriptors.
