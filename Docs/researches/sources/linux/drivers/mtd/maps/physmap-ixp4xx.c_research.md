# Research: sources/linux/drivers/mtd/maps/physmap-ixp4xx.c

## Purpose
`physmap-ixp4xx.c` adds Intel IXP4xx-specific map operations for OF physmap flash, handling address coherency and byte ordering quirks on the expansion bus.

## Important APIs/Data Structures
The exported helper is `of_flash_probe_ixp4xx()`. It installs `ixp4xx_read16()`, `ixp4xx_write16()`, and `ixp4xx_copy_from()` into `map_info`. Endian-specific `flash_read16()` and `flash_write16()` helpers compensate for little-endian address swizzling and big-endian byte swap requirements.

## Control Flow
The helper returns unless the DT node is compatible with `intel,ixp4xx-flash`. For matching nodes it overwrites map read/write/copy-from callbacks and leaves `copy_to` NULL, then logs initialization. Copy-from reads 16-bit words and reconstructs byte streams while handling unaligned starts and trailing bytes.

## Dependencies
The file depends on OF, platform devices, MTD map helpers, and CPU endian configuration. Kconfig selects complex mappings and big-endian CFI byte swap on big-endian CPUs as needed.

## Integration Points
`physmap-core.c` calls the helper during OF map setup before probing the flash chip. The customized map operations are used by generic CFI/Jedec probe and MTD access paths.

## Risks
Only 16-bit access is supported. Incorrect DT compatibility or bank width could lead to wrong commands. `copy_to` is NULL, so write-copy behavior depends on chip drivers using the provided word write path.

## Test/Build Signals
Build is controlled by `CONFIG_MTD_PHYSMAP_IXP4XX`. Runtime success logs IXP4xx-specific physmap initialization.
