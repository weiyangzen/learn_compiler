# Research: sources/linux/include/linux/mtd/cfi_endian.h

## Purpose
`mtd/cfi_endian.h` centralizes endian conversion macros for CFI flash command and query values.

## Important APIs/Data Structures
It defines CFI endian modes (`CFI_HOST_ENDIAN`, `CFI_LITTLE_ENDIAN`, `CFI_BIG_ENDIAN`), `CFI_DEFAULT_ENDIAN` selected from configuration, predicates `cfi_be()`, `cfi_le()`, `cfi_host()`, and conversion macros `cpu_to_cfi*()`/`cfi*_to_cpu()` for 8/16/32/64-bit values.

## Control Flow
CFI code passes a map's `swap` setting to conversion macros. Host-endian maps return values unchanged; big- or little-endian maps route through the matching CPU endian conversion helpers.

## Dependencies
It depends on architecture byte-order conversion macros from `asm/byteorder.h` and CFI endian configuration symbols.

## Integration Points
Included by `mtd/cfi.h` and used by CFI map/command-set drivers when reading query data and constructing flash commands.

## Risks
The `map->swap` value must match hardware wiring. Wrong default endian selection can make flash probing fail or issue byte-swapped commands.

## Test/Build Signals
Build with host, little, and big endian CFI default configurations. Runtime signals include successful CFI query reads and command execution on byte-swapped and native-endian maps.
