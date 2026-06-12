# Research: sources/linux/drivers/net/phy/aquantia/aquantia_firmware.c

## Purpose

This file loads Aquantia PHY firmware when the PHY has not already initialized firmware. It supports firmware from an NVMEM cell or a filesystem firmware name, validates image structure and CRCs, writes DRAM/IRAM sections through the PHY mailbox, and releases the microprocessor from reset.

## Important APIs/Data Structures

- `struct aqr_fw_header` describes packed 24-bit offsets and sizes for IRAM and DRAM sections.
- `enum aqr_fw_src` identifies NVMEM versus filesystem firmware for logging.
- `aqr_firmware_load()` is the public entry used by probe.
- `aqr_fw_boot()` parses, validates, and boots a firmware image.
- `aqr_fw_load_memory()` writes section words through `VEND1_GLOBAL_MAILBOX_INTERFACE*` registers and validates mailbox CRC.

## Control Flow

`aqr_firmware_load()` first calls `aqr_wait_reset_complete()`. If firmware is present, it returns. On timeout it tries `aqr_firmware_load_nvmem()` first, allowing `-EPROBE_DEFER`, then falls back to `aqr_firmware_load_fs()`. `aqr_fw_boot()` checks the file CRC, reads the primary offset, validates the header and section bounds, extracts a version string, stalls the microprocessor, loads DRAM then IRAM, clears reset/low-power bits, asserts reset briefly, and releases the processor.

## Dependencies

The file depends on firmware loader APIs, NVMEM consumer APIs, `crc_itu_t`, unaligned endian accessors, phylib MMD register helpers, and shared Aquantia register definitions from `aquantia.h`.

## Integration Points

The main driver calls `aqr_firmware_load()` during `aqr107_probe()`. Device firmware may provide an NVMEM cell named `firmware` or a `firmware-name` property for filesystem loading. Firmware success is later observed by `aqr_wait_reset_complete()` and fingerprint building in the main file.

## Risks

Firmware parsing uses several computed offsets, so bounds checks are essential. The loader assumes word-aligned sections and little-endian firmware words. If NVMEM returns an error other than defer, the filesystem fallback must be present. Mailbox writes do not check every intermediate `phy_write_mmd()` return in `aqr_fw_load_memory()`, making the final CRC check an important failure detector.

## Test/Build Signals

Build signal is `CONFIG_AQUANTIA_PHY` selecting `CRC_ITU_T` and linking this file into `aquantia.o`. Runtime signals include "loading firmware version" logs, reset-complete polling succeeding after boot, and no CRC mismatch messages from file or mailbox validation.
