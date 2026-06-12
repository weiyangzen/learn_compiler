# Research: sources/linux/drivers/char/nwflash.c

## Purpose
Implements a NetWinder flash ROM misc device that can read the boot flash and, when explicitly enabled, erase and rewrite flash blocks in place.

## Important APIs/Data Structures
- `flash_read()`, `flash_write()`, `flash_llseek()`, `flash_ioctl()`: misc-device user ABI.
- `get_flash_id()`: probes flash vendor/device IDs and detects 1 MiB vs 4 MiB parts.
- `erase_block()` and `write_block()`: low-level flash command sequences with retry/verify logic.
- `kick_open()`: toggles CPLD bits to open the hardware write gate.
- Global state: `FLASH_BASE`, `gbFlashSize`, `gbWriteEnable`, `gbWriteBase64Enable`, `flashdebug`.

## Control Flow
- `nwflash_init()` runs only on NetWinder hardware, ioremaps the flash window, probes the chip ID, prints size information, and registers the misc device.
- Reads are simple buffered copies from the remapped flash window under `nwflash_mutex`.
- Writes require prior ioctl enablement, optionally forbid the lowest 64 KiB unless separately enabled, clamp to flash size, then iterate block by block:
  - erase the containing 64 KiB block with retries,
  - write bytes with per-byte status polling and retry windows,
  - verify contents after programming.
- `flash_ioctl()` is the safety gate controlling whether writes are allowed at all.

## Dependencies
- Tied to NetWinder-specific DEC21285 mapping and CPLD helpers from `asm/nwflash.h`.
- Uses misc core, `ioremap`, explicit I/O port accesses, sleep/delay helpers, and two mutexes for serialization.

## Integration Points
- Exposes `/dev/nwflash` for user-space flash maintenance.
- Hardware integration depends on CPLD write-enable control and on the flash command set matching the expected Intel devices.

## Risks
- This file can overwrite the only boot flash in the machine; failure modes include permanent unbootability.
- Safety depends on write-enable ioctls and the separate first-64-KiB gate, but once enabled the path performs destructive erase/program operations.
- Error handling returns partial progress via `written`, so interrupted writes can leave blocks erased or partially rewritten.

## Test/Build Signals
- Registered by `module_init(nwflash_init)` and gated by `machine_is_netwinder()`.
- `flashdebug` module parameter enables additional progress logging.
- No dedicated tests are present; chip-ID probing and runtime verification inside `erase_block()` / `write_block()` are the main correctness signals.
