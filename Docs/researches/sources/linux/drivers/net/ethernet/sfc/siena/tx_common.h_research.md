# Research: sources/linux/drivers/net/ethernet/sfc/siena/tx_common.h

## Purpose
`tx_common.h` declares the shared Siena TX queue lifecycle, completion, mapping, and fallback APIs used by `tx.c`, channel code, and NIC-specific operations.

## Important APIs/data structures
- Queue lifecycle: `efx_siena_probe_tx_queue()`, `efx_siena_init_tx_queue()`, `efx_siena_fini_tx_queue()`, `efx_siena_remove_tx_queue()`.
- Buffer state helper: `efx_tx_buffer_in_use()`, which treats nonzero `len` or `EFX_TX_BUF_OPTION` as occupied.
- Completion APIs: `efx_siena_xmit_done_check_empty()` and `efx_siena_xmit_done()`.
- Error/mapping APIs: `efx_siena_enqueue_unwind()`, `efx_siena_tx_map_chunk()`, `efx_siena_tx_map_data()`, `efx_siena_tx_max_skb_descs()`, and `efx_siena_tx_tso_fallback()`.
- `efx_siena_separate_tx_channels` is declared as an external configuration variable.

## Control flow
The header itself only provides one inline predicate. The declared functions implement queue setup, descriptor insertion, completion reclamation, and fallback segmentation in `tx_common.c`.

## Dependencies
It depends on `struct efx_tx_queue`, `struct efx_tx_buffer`, DMA address types, SKB types, and TX buffer flag constants from the surrounding Siena driver headers.

## Integration points
`tx.c` uses the mapping, unwind, and fallback declarations directly. Channel setup and teardown use the lifecycle declarations. Hardware event handlers use completion declarations.

## Risks
`efx_tx_buffer_in_use()` encodes the completion path's definition of a live descriptor. Changing it without matching descriptor flag semantics can create false spurious-completion resets or missed cleanup.

## Test/build signals
Build signals include all declarations matching `tx_common.c` and callers. Runtime signals are TX queue allocation/removal, completion handling, and error unwind paths.
