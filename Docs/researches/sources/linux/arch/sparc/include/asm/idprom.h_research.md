# Research: sources/linux/arch/sparc/include/asm/idprom.h

## Purpose
Describes the SPARC IDPROM layout and exports the initialization hook used to read platform identity data such as machine type, Ethernet address, manufacture date, and serial number.

## Important APIs/Data Structures
- `struct idprom` is the core data structure and encodes format byte, machine type, MAC address, manufacture date, 24-bit serial number, checksum, and reserved tail bytes.
- Exports `extern struct idprom *idprom`.
- Exports `void idprom_init(void)`.

## Control Flow
Boot code calls `idprom_init()` to populate the global `idprom` pointer from firmware/platform storage. Later machine-detection and PROM-facing code reads fields from the loaded structure rather than querying firmware repeatedly.

## Dependencies
- Includes `<linux/types.h>` for fixed-width field types.
- Feeds higher-level machine classification code such as `machines.h`.

## Integration Points
Machine identification, networking default MAC handling, and legacy SPARC platform setup all depend on this format matching the underlying PROM content.

## Risks
Bitfield use for the 24-bit serial number is layout-sensitive and can be compiler/endianness fragile if mirrored elsewhere incorrectly. A bad checksum or wrong structure packing would misidentify the machine.

## Test/Build Signals
Build signal is any consumer compiling against `struct idprom`. Runtime signal is successful early boot identification with plausible machine type and Ethernet address values.
