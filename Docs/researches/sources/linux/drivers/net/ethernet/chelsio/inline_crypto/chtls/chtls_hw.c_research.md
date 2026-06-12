# Research: sources/linux/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls_hw.c

## Purpose
This file programs CHTLS hardware state. It allocates and frees TLS key slots, builds key contexts for AES-GCM, writes keys into adapter memory, and updates TCB fields for RX/TX TLS operation.

## Important APIs/Data Structures
- `chtls_init_kmap()` initializes the adapter key bitmap from the low-level key memory region.
- `get_new_keyid()` and `free_tls_keyid()` allocate and release TX/RX TLS key slots.
- `chtls_setkey()` is the main key programming API called after SOL_TLS setsockopt.
- `chtls_set_tcb_field_rpl_skb()` and `chtls_set_quiesce_ctrl()` send TCB updates.
- `_key_ctx`, `tls_key_req`, `key_map`, and `chtls_hws` are the main hardware programming structures.

## Control Flow
Key setup first flushes queued TX data for TX keys, allocates an skb large enough for the ULP memory write, reserves a key ID, calculates the adapter key-memory address, fills a `FW_ULPTX_WR`/`ULP_TX_MEM_WRITE`, and builds the key context with AES key material plus GHASH H. RX keys then program the TCB key ID, TLS enable/control bits, sequence number, and clear RX quiesce. TX keys initialize the TLS TX sequence counter.

## Dependencies
The file depends on Linux AES helpers, TLS crypto info structures, Chelsio key-context macros, TCB field definitions, ULP memory-write formats, socket locking, and `cxgb4_ofld_send()`.

## Integration Points
`chtls_main.c` calls `chtls_setkey()` from TLS setsockopt handling. `chtls_io.c` later references the key ID through `keyid_to_addr()` and reads TX keys with `ULP_TX_SC_MEMRD`. `chtls_cm.c` calls `free_tls_keyid()` on socket destruction.

## Risks
Key material handling is sensitive. The file computes GHASH H with AES and then clears local AES state and user key storage, so errors can expose or corrupt keys. Failure paths after key ID allocation must release bitmap bits. TCB programming order matters for RX TLS enablement; enabling before key/sequence state is valid can break decryption.

## Test/Build Signals
Build requires Chelsio crypto key-context definitions and Linux TLS AES-GCM structs. Runtime signals include successful TLS_RX and TLS_TX setsockopt, key bitmap accounting through `adap->chcr_stats.tls_key`, no `-ENOSPC` under normal key counts, and valid RX decryption/TX encryption after key programming.
