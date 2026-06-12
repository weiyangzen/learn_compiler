# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_shared_buf.c

## Purpose
Implements devlink shared-buffer support for NFP PFs. It discovers firmware-advertised shared buffers, registers them with devlink, and provides pool get/set operations through the NFP mailbox.

## Important APIs/Data Structures
- `nfp_shared_buf_register()` reads shared-buffer count and descriptor table runtime symbols, stores descriptors in `pf->shared_bufs`, and registers each buffer with devlink.
- `nfp_shared_buf_unregister()` unregisters all shared buffers and frees descriptor storage.
- `nfp_shared_buf_pool_get()` retrieves pool type, threshold type, size, and cell size from firmware.
- `nfp_shared_buf_pool_set()` validates size alignment and programs pool size/threshold type.
- Internal `nfp_shared_buf_pool_unit()` finds a buffer's pool-size unit.

## Control Flow
Registration is skipped when no mailbox exists or firmware reports no buffers. Otherwise the descriptor table is mapped, copied entry-by-entry to tolerate larger future entries, and each buffer is registered with devlink. Pool get/set translate between firmware units and devlink byte sizes, using mailbox commands for firmware state.

## Dependencies
Uses devlink shared-buffer APIs, NFP mailbox commands, runtime symbol mapping, NFP ABI shared-buffer structures, and PF state from `nfp_main.h`.

## Integration Points
PF probe calls registration before devlink registration; PF remove unregisters buffers. Devlink callbacks elsewhere can call the pool get/set helpers to serve user-space devlink shared-buffer commands.

## Risks
Firmware entry sizes may grow, so the code deliberately copies only the known struct size. Pool sizes must be multiples of the firmware unit. Partial registration failures must unregister already registered buffers and release mapped CPP areas.

## Test/Build Signals
Build signals include devlink and mailbox ABI declarations. Runtime signals include `devlink sb` listing advertised buffers, pool get showing byte sizes matching firmware units, pool set rejecting unaligned sizes, and remove/error paths leaving no registered shared-buffer objects behind.
