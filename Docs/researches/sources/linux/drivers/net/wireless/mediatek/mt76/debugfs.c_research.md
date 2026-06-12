# Research: sources/linux/drivers/net/wireless/mediatek/mt76/debugfs.c

## Purpose

This file provides common debugfs support for mt76 devices. It exposes register read/write helpers, NAPI threaded-mode control, queue state views, EEPROM/OTP blobs, and shared formatting helpers for chip drivers.

## Important APIs and Data Structures

- `mt76_register_debugfs_fops()` creates the `mt76` debugfs directory under the wiphy debugfs directory and registers common entries.
- `mt76_queues_read()` prints TX queue head/tail/queued counters.
- `mt76_seq_puts_array()` formats signed byte arrays into a `seq_file`.
- `fops_regval` reads/writes `dev->debugfs_reg` through `__mt76_rr()` and `__mt76_wr()`.
- `fops_napi_threaded` exposes `dev->napi_dev->threaded` for MMIO devices.
- `mt76_rx_queues_read()` prints RX queue state, with USB queue accounting inverted to report hardware queued entries.

## Control Flow

Debugfs registration chooses chip-supplied file operations for `regval` when provided, otherwise uses the default raw register operations. It then creates entries for LED pin, selected register index, register value, threaded NAPI, EEPROM, optional OTP, and RX queues.

Read/write callbacks are direct: `regidx` selects a register, `regval` accesses it, and `napi_threaded` calls `dev_set_threaded()` only when the device is MMIO and the requested state differs.

## Dependencies

The file depends on `mt76.h`, Linux debugfs helpers, `seq_file`, netdevice threaded NAPI support, and mt76 queue/device structures. It assumes `wiphy->debugfsdir` is available.

## Integration Points

- Chip drivers call `mt76_register_debugfs_fops()` during debugfs setup.
- TX queue views use `dev->phy.q_tx`; RX queue views use `dev->q_rx`.
- EEPROM and OTP blobs are populated elsewhere in mt76 core/chip code.
- Default register access routes through common mt76 MMIO helpers.

## Risks

- `debugfs_create_file_unsafe()` relies on device lifetime management; callers must unregister debugfs with the wiphy/device lifecycle.
- Raw register access can be dangerous on unsupported registers and is intended for debugging.
- `napi_threaded` is rejected for non-MMIO devices, but queue/debugfs entries still exist for other transports.

## Test/Build Signals

Build coverage comes from `debugfs.o` in the mt76 core. Runtime checks include presence of debugfs entries, successful `regidx`/`regval` access on MMIO devices, NAPI threaded toggling, readable TX/RX queue tables, and EEPROM/OTP blob visibility.
