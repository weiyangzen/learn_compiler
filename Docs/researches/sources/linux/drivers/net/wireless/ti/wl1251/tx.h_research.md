# Research: sources/linux/drivers/net/wireless/ti/wl1251/tx.h

## Purpose
`tx.h` defines wl1251 firmware TX descriptor and completion formats, TX alignment helpers, status bits, queue mapping, and public TX worker/completion APIs.

## Important APIs/Data Structures
Important structures are packed `struct tx_control`, `struct tx_double_buffer_desc`, and `struct tx_result`. Macros include `TX_STATUS_DATA_OUT_COUNT_MASK`, `WL1251_TX_ALIGN()`, and `WL1251_TKIP_IV_SPACE`. `wl1251_tx_get_queue()` maps mac80211 queue indexes to firmware QoS access categories.

## Control Flow
No standalone runtime flow exists in the header. Its comments document the firmware double-buffer TX protocol and cyclic completion ring ownership rules (`done_1`/`done_2`).

## Dependencies
It includes `linux/bitops.h` and `acx.h` for QoS queue constants. `tx.c` consumes all descriptor definitions and status bits.

## Integration Points
`main.c` uses descriptor size for `extra_tx_headroom`. `init.c` configures firmware queues using compatible access-category values. Completion and flush paths depend on `FW_TX_CMPLT_BLOCK_SIZE` from command/ACX context.

## Risks
All structures are firmware ABI-sensitive. Bitfields in `struct tx_control` are compact and compiler-layout sensitive, although this matches the existing kernel driver assumptions. Queue mapping must remain consistent with firmware EDCA configuration.

## Test/Build Signals
Build checks packed structure references. Runtime validation is successful TX descriptor acceptance, correct TX completion status parsing, and stable QoS queue behavior.
