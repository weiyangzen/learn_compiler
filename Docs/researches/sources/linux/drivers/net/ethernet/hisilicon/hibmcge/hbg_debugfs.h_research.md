# Research: sources/linux/drivers/net/ethernet/hisilicon/hibmcge/hbg_debugfs.h

## Purpose
Declares the HIBMCGE debugfs lifecycle API.

## Important APIs/Data Structures
Exports `hbg_debugfs_register`, `hbg_debugfs_unregister`, and `hbg_debugfs_init(struct hbg_priv *priv)`. It forward-depends on `struct hbg_priv` from common driver headers included by users.

## Control Flow
No executable flow. The header separates module-global debugfs root registration from per-device debugfs node creation.

## Dependencies
Implemented by `hbg_debugfs.c` and consumed by `hbg_main.c`.

## Integration Points
Used during HIBMCGE module init/exit and per-device init. It connects optional diagnostic files to the PCI driver lifecycle.

## Risks
Prototype mismatch would break driver build. Because debugfs is nonessential, callers should not rely on these functions for device operation.

## Test/Build Signals
Successful HIBMCGE compilation and creation/removal of debugfs entries during module load/unload are the expected signals.
