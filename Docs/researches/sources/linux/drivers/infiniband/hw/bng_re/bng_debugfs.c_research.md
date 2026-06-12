# Research: sources/linux/drivers/infiniband/hw/bng_re/bng_debugfs.c

## Purpose

This file provides minimal debugfs lifecycle support for the `bng_re` driver. It creates a top-level `bng_re` debugfs directory at module load time and per-PCI-device directories during device initialization.

## Important APIs/Data Structures

- Static `struct dentry *bng_re_debugfs_root` stores the top-level debugfs directory.
- `bng_re_register_debugfs()` creates `/sys/kernel/debug/bng_re`.
- `bng_re_unregister_debugfs()` removes the top-level directory.
- `bng_re_debugfs_add_pdev(struct bng_re_dev *rdev)` creates a child directory named after the PCI device and stores it in `rdev->dbg_root`.
- `bng_re_debugfs_rem_pdev(struct bng_re_dev *rdev)` recursively removes the per-device directory and clears `rdev->dbg_root`.

## Control Flow

Module initialization calls the register helper before auxiliary-driver registration. Device initialization calls the add helper after firmware/device setup has progressed far enough to expose the device. Device uninitialization removes the per-device tree before tearing down firmware and resources. Module exit removes the global root after unregistering the auxiliary driver.

## Dependencies

The file depends on Linux debugfs, PCI device naming, RDMA device headers, and `struct bng_re_dev` from `bng_re.h`. It includes BNGE and firmware/resource headers because `bng_re.h` and surrounding driver conventions require the broader type context.

## Integration Points

The main integration is with `bng_dev.c`: `bng_re_mod_init()`/`bng_re_mod_exit()` call global registration helpers, and `bng_re_dev_init()`/`bng_re_dev_uninit()` call per-device add/remove helpers.

## Risks

No debugfs file entries are currently created under the directories, so the tree is only a placeholder. The code does not check `debugfs_create_dir()` return values, which is common for debugfs but means failures are silently ignored. Per-device removal must tolerate `NULL` or failed roots through debugfs semantics.

## Test/Build Signals

With debugfs enabled and the module loaded, the top-level `bng_re` directory should appear. After probing a supported auxiliary device, a child directory named by `dev_name(&pdev->dev)` should appear and disappear on removal. Build coverage requires `CONFIG_DEBUG_FS`-compatible debugfs stubs or real debugfs APIs.
