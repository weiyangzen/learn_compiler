# Research: sources/linux/drivers/char/ps3flash.c

## Purpose
Implements PS3 flash storage access as a misc device and as a kernel-facing PS3 OS-area flash backend, using a bounce-buffer cache with explicit writeback.

## Important APIs/Data Structures
- `struct ps3flash_private`: per-device cache state with mutex, cached chunk tag, dirty flag, and chunk size in sectors.
- `ps3flash_fetch()` / `ps3flash_writeback()`: cache fill and flush logic around the bounce buffer.
- `ps3flash_read()` / `ps3flash_write()`: shared core for both user and kernel callers.
- `ps3flash_user_read()` / `ps3flash_user_write()`: misc-device file operations.
- `ps3flash_kernel_ops`: OS-area integration hooks (`read`, `write`).
- `ps3flash_interrupt()`: completes asynchronous storage operations.

## Control Flow
- `ps3flash_probe()` validates flash-region alignment to `FLASH_BLOCK_SIZE`, checks the presence of the global bounce buffer, enforces a single supported flash device, allocates private state, configures bounce-buffer geometry, sets up the PS3 storage layer, registers the misc device, and then registers kernel OS-area callbacks.
- Reads and writes translate file position into bounce-buffer-sized sectors, lock the private mutex, fetch or write back cached chunks as needed, copy to or from user/kernel memory, and advance position.
- Kernel writes are made synchronous by forcing `ps3flash_writeback()` immediately after `ps3flash_write()`.
- `flush` and `fsync` both push dirty cache contents to backing storage.

## Dependencies
- Depends on PS3 system bus and storage infrastructure (`ps3stor_*`, `lv1_storage_get_async_status`, `ps3_os_area_flash_register`).
- Requires a preallocated global bounce buffer (`ps3flash_bounce_buffer`) from the PS3 storage layer.

## Integration Points
- Exposes `/dev/ps3flash` as a misc device.
- Registers `ps3flash_kernel_ops` so other PS3 kernel components can access flash through the same buffered implementation.
- The interrupt handler integrates with the hypervisor-backed async storage completion model.

## Risks
- Only one flash device is supported globally; probing more than one returns `-EBUSY`.
- Cache correctness depends on `tag`/`dirty` discipline, especially on partial writes and cross-chunk transitions.
- Bounce-buffer size and flash-region alignment are mandatory assumptions; if platform firmware changes them, probe fails.

## Test/Build Signals
- Registered by `module_init(ps3flash_init)`.
- Successful probe logs the assigned misc minor.
- No dedicated tests are present; runtime validation comes from alignment checks, storage setup success, and explicit writeback paths.
