# Research: sources/linux/drivers/pci/pcie/ptm.c

## Purpose

`ptm.c` implements PCIe Precision Time Measurement support. It discovers PTM capabilities, determines PTM root/requester/responder roles, enables and disables PTM recursively along the upstream path, preserves PTM state across suspend/resume, and optionally exposes PTM context through debugfs callbacks.

## Important APIs/Data Structures

Important PCI core APIs are `pci_ptm_init()`, `pci_save_ptm_state()`, `pci_restore_ptm_state()`, `pci_enable_ptm()`, `pci_disable_ptm()`, `pci_suspend_ptm()`, `pci_resume_ptm()`, and `pcie_ptm_enabled()`. Debugfs APIs are `pcie_ptm_create_debugfs()` and `pcie_ptm_destroy_debugfs()` when debugfs is enabled.

The implementation uses `dev->ptm_cap`, `dev->ptm_granularity`, `dev->ptm_root`, `dev->ptm_responder`, `dev->ptm_requester`, and atomic `dev->ptm_enable_cnt`. Debugfs uses `struct pci_ptm_debugfs` and operation callbacks supplied by a PTM-capable component.

## Control Flow

`pci_ptm_init()` runs during device setup, finds the PTM extended capability, initializes enable count, allocates save state, reads capability fields, and derives effective granularity. If an upstream PTM-capable partner exists, endpoint granularity is the maximum along the path; otherwise a PTM Root-capable device becomes root. RCiEP granularity is set unknown when its associated time source cannot be found.

`pci_enable_ptm()` recursively enables the upstream PTM path before enabling the target. Reference counting prevents duplicate register programming for multiple users. `__pci_enable_ptm()` validates role by PCIe type, writes PTM Control enable/root/granularity fields, and logs the effective granularity. `pci_disable_ptm()` decrements the count, disables when the count reaches zero, then disables the upstream partner.

Suspend disables hardware PTM while preserving the enable count; resume reenables if the count is nonzero. Debugfs creation validates a capability callback, creates a directory, and conditionally exposes context update, validity, clocks, and timestamp registers through callback-backed files.

## Dependencies

The file depends on PCIe extended capability access, upstream bridge discovery, saved capability buffers, atomics, debugfs, mutexes for debugfs state, and PTM operation callbacks from component drivers.

## Integration Points

`pci.h` declares PTM hooks and stubs. Drivers can call `pci_enable_ptm()`/`pci_disable_ptm()` around hardware use. Component drivers that own PTM context can call debugfs creation with a `pcie_ptm_ops` table to expose device-specific timing data.

## Risks

PTM messages are local to links, so every upstream partner must support and be enabled for PTM. Recursive reference counting must stay balanced or upstream PTM may remain enabled or be disabled too early. Role validation intentionally rejects unsupported port types. Debugfs callbacks are optional; missing callbacks return `-EOPNOTSUPP`, and locking must protect mutable PTM context.

## Test/Build Signals

Build signals include `CONFIG_PCIE_PTM` and `CONFIG_DEBUG_FS` combinations. Runtime signals include PTM capability discovery, `PTM enabled` logs with root/granularity information, balanced enable/disable counts, preserved PTM across suspend/resume, `pcie_ptm_enabled()` state, and debugfs files appearing only when capability and visibility callbacks allow them.
