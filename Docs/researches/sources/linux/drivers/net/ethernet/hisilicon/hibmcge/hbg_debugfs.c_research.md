# Research: sources/linux/drivers/net/ethernet/hisilicon/hibmcge/hbg_debugfs.c

## Purpose
Provides debugfs diagnostics for HIBMCGE rings, IRQ state, MAC filter table, and NIC state.

## Important APIs/Data Structures
Exports `hbg_debugfs_register`, `hbg_debugfs_unregister`, and `hbg_debugfs_init`. Internal readers include `hbg_dbg_tx_ring`, `hbg_dbg_rx_ring`, `hbg_dbg_irq_info`, `hbg_dbg_mac_table`, and `hbg_dbg_nic_state`. Uses `struct hbg_dbg_info`, the global `hbg_dbgfs_root`, and `struct seq_file`.

## Control Flow
Module init creates `/sys/kernel/debug/hibmcge`. Per-device init creates a PCI-name directory and registers devm seqfiles for each debug view. Readers fetch the netdev from `s->private`, derive `hbg_priv`, then print ring occupancy, FIFO occupancy, IRQ enable/count flags, MAC table entries, or state bits.

## Dependencies
Depends on debugfs, seq_file, PCI names, string boolean helpers, `hbg_hw` register helpers, IRQ metadata, and TX/RX queue helper functions.

## Integration Points
Called from HIBMCGE module init/exit and device initialization. It exposes internal state used by TX/RX, IRQ, reset, and MAC filtering code without changing runtime behavior.

## Risks
Debugfs creation failures are intentionally ignored, so diagnostics may be absent. Readers access live driver state without heavy locking, so output is best-effort and can race with open/stop/reset.

## Test/Build Signals
Build requires `CONFIG_DEBUG_FS` compatible helpers. Runtime signal is the presence of `hibmcge/<pci>/tx_ring`, `rx_ring`, `irq_info`, `mac_table`, and `nic_state` files with plausible values.
