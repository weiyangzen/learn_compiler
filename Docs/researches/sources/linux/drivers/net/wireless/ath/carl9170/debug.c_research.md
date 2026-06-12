# Research: sources/linux/drivers/net/wireless/ath/carl9170/debug.c

## Purpose

`debug.c` implements the CARL9170 driver's debugfs interface. It exposes runtime state for USB URBs, TX/RX queues, AMPDU windows, firmware restart state, PHY noise, hardware counters, register snapshots, virtual interfaces, power-save state, and manual recovery hooks.

## Important APIs and data structures

- `struct carl9170_debugfs_fops` wraps per-file read/write callbacks, buffer sizing, permissions, and the minimum `enum carl9170_device_state` required before access.
- `carl9170_debugfs_read()` and `carl9170_debugfs_write()` are the shared debugfs file operations. They allocate temporary buffers with `vmalloc()`, check `ar->mutex` and device state, then dispatch to per-file callbacks.
- `DEBUGFS_DECLARE_*` and `DEBUGFS_READONLY_FILE` macros generate the static callback tables used by `debugfs_create_file_aux()`.
- Hardware-stat helpers `UPDATE_COUNTER`, `TALLY_SUM_UP`, `DEBUGFS_HW_TALLY_FILE`, and `DEBUGFS_HW_REG_FILE` read register groups declared in `debug.h`.
- `carl9170_debugfs_register()` creates all entries under the wiphy debugfs directory, and `carl9170_debugfs_unregister()` removes the tree.

## Control flow

Debugfs reads enter `carl9170_debugfs_read()`, retrieve the auxiliary `carl9170_debugfs_fops`, allocate the configured read buffer, lock `ar->mutex`, reject insufficient device state, call the concrete read callback, and copy the result to user space. Writes follow the same pattern but use `mutex_trylock()` and copy user data into a bounded vmalloc buffer before calling the concrete write callback.

The file-specific callbacks mostly snapshot driver state under the relevant locks. Queue and AMPDU views walk `sk_buff_head` lists, RCU lists, and per-TID locks. Hardware views use `carl9170_read_reg()` or `carl9170_read_mreg()`. The `bug` file can request full USB reset, normal restart, MAC reset, or PHY/channel reinitialization. The `erp` file parses and stores the ERP mode override.

## Dependencies

- Internal headers: `carl9170.h` for `struct ar9170` state and helpers, `cmd.h` for command/register access.
- Kernel APIs: debugfs auxiliary files, vmalloc/vfree, mutexes, spinlocks, RCU, SKB queues, simple user-buffer helpers, and jiffies conversion.
- Register and stat definitions come indirectly from `debug.h`, `hw.h`, and `phy.h`.

## Integration points

- `main.c` registers debugfs after `ieee80211_register_hw()` and unregisters it before hardware removal.
- `phy.c` supplies `carl9170_get_noisefloor()` for the `phy_noise` file.
- `mac.c` supplies `carl9170_mac_reset()` and `carl9170_set_channel()` paths used by the `bug` file.
- TX/RX/USB paths update the counters and queues that debugfs reports.

## Risks

- The raw `hw_iowrite32` and `hw_ioread32` files expose direct register access. Range and alignment checks are present, but misuse can still destabilize live hardware.
- Several debug views walk mutable runtime queues; correctness depends on the chosen combination of RCU, queue locks, and per-TID spinlocks.
- `carl9170_debugfs_write()` returns the callback's return code directly. Most writers return `count` on success, but a new writer that returns `0` would look like a short/no-op write.
- The hardware tally macros allocate dynamic buffers internally; error paths that return a vmalloc buffer with negative `*ret` rely on the common read wrapper to free it.

## Test and build signals

- Build coverage depends on `CONFIG_CARL9170_DEBUGFS`; without it this file is not part of the driver.
- Useful manual signals are presence of debugfs entries under the wiphy directory, successful reads of `qos_stat`, `mem_usage`, `phy_noise`, and register dump files while the device is started, and `-ENODEV`/`-EAGAIN` behavior when the device state is unsuitable.
- Register access paths should be tested only on hardware or a controlled emulation setup because they write device registers directly.
