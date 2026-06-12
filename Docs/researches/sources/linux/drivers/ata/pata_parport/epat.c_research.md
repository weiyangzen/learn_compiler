# Research: sources/linux/drivers/ata/pata_parport/epat.c
## Purpose
This file implements Shuttle's EPAT parallel ATA protocol, including optional support for newer EP1284/c7/c8 variants used by later LS-120 devices. It is one of the more feature-rich backends because it supports multiple read encodings, EPP modes, and a protocol-specific self-test.

## Important APIs/Data Structures
Key elements are the `epatc8` module parameter, the three-bank `cont_map`, the internal-register helpers `WR/RR` and taskfile helpers `WRi/RRi`, plus `epat_test_proto()`, `epat_connect()`, `epat_disconnect()`, and the mode-specific register/block callbacks. The `struct pi_protocol epat` object is registered manually through explicit module init and exit functions.

## Control Flow
Initialization optionally forces `epatc8` on when the corresponding Kconfig boolean is selected. During attachment, `epat_connect()` performs a chip-programming sequence, optionally initializes extra c7/c8 registers, and switches into EPP mode when requested; `epat_test_proto()` then verifies both register echo and a 512-byte scratch pattern before the core accepts the adapter.

## Dependencies
The file depends on the shared `pata_parport` interfaces, raw port I/O macros, module parameters, and the Kconfig-controlled `CONFIG_PATA_PARPORT_EPATC8` path. It also assumes the core can call `test_proto()` while temporarily claiming the parport.

## Integration Points
Unlike simpler backends, this one uses custom `epat_init()` and `epat_exit()` functions so it can seed `epatc8` before calling `pata_parport_register_driver()`. The runtime interface exposed to the core is still a standard `struct pi_protocol`, so libata sees it as just another PIO-only transport.

## Risks
There are effectively two initialization tracks in one file: the original EPAT path and the newer c7/c8 path, both expressed through opaque magic-register sequences. The correctness of block transfers also depends on carefully matched tail handling in the various mode-specific read paths, so seemingly small changes can break only the final bytes of a sector.

## Test/Build Signals
`epat_test_proto()` and `epat_log_adapter()` provide explicit runtime validation and version reporting, including the adapter's internal chip version. Build-time signals are the `epatc8` module parameter and the optional Kconfig bool that forces support for newer Shuttle chips.
