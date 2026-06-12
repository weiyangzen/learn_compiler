# Research: sources/linux/lib/crc/crc32-main.c

## Purpose
Provides the common CRC32, CRC32 big-endian, and CRC32C exported APIs, with generic table helpers and optional architecture dispatch.

## Important APIs/Data Structures
Defines generic helpers `crc32_le_base()`, `crc32_be_base()`, and `crc32c_base()`, exports `crc32_le()`, `crc32_be()`, `crc32c()`, and when optimized builds are enabled exports `crc32_optimizations()`.

## Control Flow
The base helpers use generated lookup tables from `crc32table.h`. With `CONFIG_CRC32_ARCH`, the file includes `$(SRCARCH)/crc32.h`, allowing the architecture header to define `crc32_*_arch()` and init hooks. Without it, all arch helpers map directly to the base implementations.

## Dependencies
Depends on `linux/crc32.h`, generated `crc32table.h`, `CONFIG_CRC32_ARCH`, and architecture-specific headers/objects selected by the Makefile.

## Integration Points
This is the exported API layer for drivers, filesystems, and protocols. Architecture accelerators plug in by overriding only the inline arch helpers while preserving the same exported symbols.

## Risks
Generated table headers must match the polynomial constants in the generator. Architecture headers assume base helpers are visible before inclusion. `crc32_optimizations()` exists only when arch optimization is configured, so callers must account for configuration.

## Test/Build Signals
Signals include generated table build dependencies, exported CRC symbols, arch initcall execution where defined, and CRC KUnit tests for LE, BE, and CRC32C.
