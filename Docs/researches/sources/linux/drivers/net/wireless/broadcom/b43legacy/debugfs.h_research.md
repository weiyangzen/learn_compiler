# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/debugfs.h

## Purpose
`debugfs.h` declares the b43legacy debugfs interface and provides no-op stubs when debug support is disabled. It also defines dynamic debug feature IDs and the per-device debugfs state layout used by `debugfs.c`.

## Important APIs and Data Structures
- `enum b43legacy_dyndbg` lists dynamic debug toggles for transmit power, DMA overflow injection, verbose DMA, fast periodic work, and periodic-work stop.
- `struct b43legacy_txstatus_log` stores a circular log of TX status records plus a spinlock.
- `struct b43legacy_dfs_file` caches one debugfs read buffer and its length.
- `struct b43legacy_dfsentry` holds the device pointer, debugfs dentry, file buffers, TX status log, and dynamic-debug boolean array.
- Public APIs include `b43legacy_debug()`, init/exit, add/remove device, and TX status logging.

## Control Flow
When `CONFIG_B43LEGACY_DEBUG` is enabled, declarations are implemented in `debugfs.c`. When disabled, all public functions become inline stubs and `b43legacy_debug()` returns false, allowing callers to compile without conditional code.

## Dependencies
The enabled path depends on kernel debugfs types, spinlocks, and b43legacy TX status definitions. The disabled path has minimal dependencies and exists to keep call sites simple.

## Integration Points
`b43legacy.h` includes this header so `struct b43legacy_wldev` can embed a `struct b43legacy_dfsentry *` under debug builds. `main.c` and `debugfs.c` use lifecycle APIs, while `dma.c` and periodic code check dynamic debug flags.

## Risks
The structure contains file slots that are not all created in the current `debugfs.c`, so adding files requires keeping offsets and creation logic synchronized. Stubs must preserve call signatures so feature-disabled builds keep compiling. The dynamic-debug enum order must match the boolean array indexing expected by debugfs creation.

## Test/Build Signals
Build both `CONFIG_B43LEGACY_DEBUG=y` and `n`. Enabled builds should link `debugfs.o` and expose debugfs state; disabled builds should remove debugfs behavior without unresolved symbols or dead references.
