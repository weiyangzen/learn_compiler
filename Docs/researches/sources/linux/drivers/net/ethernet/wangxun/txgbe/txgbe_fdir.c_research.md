# Research: sources/linux/drivers/net/ethernet/wangxun/txgbe/txgbe_fdir.c

## Purpose
`txgbe_fdir.c` implements TXGBE Flow Director hashing, signature filters, perfect filters, hardware mask programming, filter restore, runtime ATR sampling, and cleanup.

## important APIs/data structures
Public functions include `txgbe_atr_compute_perfect_hash()`, `txgbe_atr()`, `txgbe_fdir_set_input_mask()`, `txgbe_fdir_write_perfect_filter()`, `txgbe_fdir_erase_perfect_filter()`, `txgbe_configure_fdir()`, and `txgbe_fdir_filter_exit()`. It uses `union txgbe_atr_input`, `union txgbe_atr_hash_dword`, `struct txgbe_fdir_filter`, `struct wx_ring`, `struct wx_tx_buffer`, and TXGBE FDIR register constants.

## control flow
ATR sampling is invoked from Tx flow after packet type decoding; it samples TCP flows on SYN or at the configured rate, builds hash input, and writes a signature filter. Perfect filter setup first programs a common input mask, computes and stores bucket hash, writes match fields and command registers, then polls for command completion. Configuration chooses signature or perfect mode based on flags, disables the secure Rx path around FDIR setup, restores saved rules, and reenables Rx.

## Dependencies
Dependencies include Linux string/types/PCI APIs, shared `wx_type.h`, `wx_lib.h`, `wx_hw.h`, and local `txgbe_type.h`/`txgbe_fdir.h`. It also depends on ethtool rule action encoding used by `txgbe_ethtool.c`.

## integration points
`txgbe_main.c` assigns `wx->atr` and `wx->configure_fdir` to these functions. `txgbe_ethtool.c` uses perfect filter APIs for user-configured ntuple rules. Reset/up paths call FDIR configuration and restore.

## Risks
FDIR programming is register-order and endian-sensitive. Only one mask per port is supported, and IPv6 masking is explicitly unsupported in perfect-filter setup. Restore can skip rules whose target ring is no longer valid. Command completion timeout only reports errors after a short poll window.

## test/build signals
Runtime validation includes FDIR init completion, ATR signature insertion under TCP traffic, ethtool ntuple rule add/delete, hardware drop/steer behavior, and rule restore after interface reset. Build signal is inclusion in `txgbe-objs`.
