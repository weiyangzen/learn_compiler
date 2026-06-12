# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_debugfs.c

## Purpose

`ixgbe_debugfs.c` implements debugfs support for ixgbe adapters. It creates per-adapter debugfs entries that let privileged users issue simple register read/write commands and trigger the driver's Tx timeout handler for debugging.

## Important APIs and Data Structures

The file maintains a module-level debugfs root `ixgbe_dbg_root` and two global command buffers: `ixgbe_dbg_reg_ops_buf` and `ixgbe_dbg_netdev_ops_buf`. It defines file operations for `reg_ops` and `netdev_ops`, plus lifecycle functions `ixgbe_dbg_adapter_init`, `ixgbe_dbg_adapter_exit`, `ixgbe_dbg_init`, and `ixgbe_dbg_exit`.

The callbacks use `struct ixgbe_adapter` from `filp->private_data`, `adapter->hw` for register access, `adapter->netdev` for netdev operations and display names, and `adapter->pdev` for per-device debugfs directory names.

## Control Flow

`ixgbe_dbg_init` creates the top-level debugfs directory named after `ixgbe_driver_name`. For each adapter, `ixgbe_dbg_adapter_init` creates a directory named with `pci_name(adapter->pdev)` and adds two mode-0600 files: `reg_ops` and `netdev_ops`.

Read callbacks share `ixgbe_dbg_common_ops_read`, which disallows partial reads, formats the adapter netdev name plus the last command buffer, checks user buffer capacity, and copies data with `simple_read_from_buffer`.

Writing `reg_ops` disallows partial writes, rejects oversized commands, copies the user command into the global register buffer, null-terminates it, then parses either `write <reg> <value>` or `read <reg>` using `sscanf`. Write commands perform `IXGBE_WRITE_REG`, read back the register, and log the result. Read commands log the current register value. Unknown commands log usage.

Writing `netdev_ops` follows the same buffering pattern and currently recognizes only `tx_timeout`, which calls `ndo_tx_timeout(adapter->netdev, UINT_MAX)` and logs that it was invoked. Adapter exit and module exit remove debugfs directories recursively.

## Dependencies

The file includes `<linux/debugfs.h>`, `<linux/module.h>`, and `ixgbe.h`. It depends on kernel debugfs APIs, `simple_open`, `simple_read_from_buffer`, `simple_write_to_buffer`, `kasprintf`, `kfree`, user-copy-safe buffer helpers, ixgbe register access macros, and the netdev operations table.

## Integration Points

Driver/module initialization calls `ixgbe_dbg_init`; adapter probe/open initialization paths call `ixgbe_dbg_adapter_init`; remove/unload paths call the matching exit functions. The register debug file integrates directly with MMIO through common ixgbe register access wrappers. The netdev debug file integrates with netdev timeout recovery by invoking the adapter's registered `ndo_tx_timeout` callback.

## Risks

Both command buffers are global rather than per-adapter, so concurrent debugfs use on multiple adapters can overwrite the visible last command. Debugfs is mode 0600 but still exposes raw MMIO register access to privileged users; incorrect writes can destabilize hardware. The parser is intentionally minimal and accepts hexadecimal register offsets without range validation. `ixgbe_dbg_common_ops_read` rejects short user buffers with `-ENOSPC` instead of supporting partial reads.

## Test and Build Signals

Build signals include compiling with debugfs support available in the kernel configuration. Runtime signals include creation and removal of the ixgbe debugfs root and per-PCI-device directories, successful `read <reg>` and `write <reg> <value>` command logging, correct `tx_timeout` invocation, and clean recursive removal during adapter removal and module unload.
