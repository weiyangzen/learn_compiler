# Research: sources/linux/drivers/net/wireless/broadcom/b43/debugfs.h

## Purpose
This header declares the optional B43 debugfs and dynamic-debug interface and provides no-op stubs when debug support is disabled.

## Important APIs and Data Structures
`enum b43_dyndbg` names dynamic debug features such as transmit power, DMA overflow, DMA verbosity, periodic work, LO, firmware, key, and verbose statistics debugging. Under `CONFIG_B43_DEBUG`, the header defines `B43_NR_LOGGED_TXSTATUS`, `struct b43_txstatus_log`, `struct b43_dfs_file`, and `struct b43_dfsentry`, including cached read buffers, per-file state, cached MMIO/SHM addresses, the TX status circular log, and dynamic debug booleans.

Declared functions are `b43_debug`, `b43_debugfs_init`, `b43_debugfs_exit`, `b43_debugfs_add_device`, `b43_debugfs_remove_device`, and `b43_debugfs_log_txstat`; disabled builds receive inline stubs.

## Control Flow
With debug enabled, B43 code can allocate per-device debugfs state, query dynamic flags, and log TX statuses. With debug disabled, calls compile to no-op behavior and `b43_debug` always returns false.

## Dependencies
The debug-enabled branch depends on debugfs dentry types and B43 TX status definitions. The disabled branch is deliberately lightweight and only needs forward declarations.

## Integration Points
This header is consumed by B43 core, DMA, TX status, and LO-related code that wants optional debugging without spreading `#ifdef CONFIG_B43_DEBUG` across all call sites.

## Risks
The struct layout is only available in debug builds, so source files must not dereference `dfsentry` members without the matching config. The dynamic debug enum order is an ABI-like internal contract with the bool array and file creation in `debugfs.c`.

## Test and Build Signals
A debug build should compile the real structures and functions and create debugfs entries. A non-debug build should compile callers against stubs with no debugfs dependency and no runtime debug behavior.
