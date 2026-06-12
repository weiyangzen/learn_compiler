# Research: sources/linux/drivers/net/ethernet/wangxun/txgbe/txgbe_fdir.h

## Purpose
`txgbe_fdir.h` declares TXGBE Flow Director hashing, rule programming, configuration, and cleanup APIs.

## important APIs/data structures
The declared functions operate on `struct wx`, `struct wx_ring`, `struct wx_tx_buffer`, and `union txgbe_atr_input`. They cover perfect hash computation, ATR sampling, input mask programming, perfect rule write/erase, FDIR configuration, and filter-list cleanup.

## control flow
The header has no direct logic. It supports call paths from Tx transmit handling, ethtool ntuple operations, and device up/reset flows.

## Dependencies
Consumers need TXGBE ATR input types and shared wx ring/buffer types from surrounding includes. Implementations are in `txgbe_fdir.c`.

## integration points
`txgbe_main.c` uses configuration and ATR declarations; `txgbe_ethtool.c` uses perfect-filter declarations.

## Risks
Because the API exposes low-level hardware programming, callers must hold the appropriate FDIR lock and validate queue/mask/action state before invoking write/erase helpers.

## test/build signals
Build validation is prototype agreement across TXGBE main, ethtool, and FDIR objects. Runtime validation is successful FDIR configuration and ntuple/ATR traffic steering.
