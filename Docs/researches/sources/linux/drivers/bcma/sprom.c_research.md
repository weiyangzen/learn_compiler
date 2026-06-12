# Research: sources/linux/drivers/bcma/sprom.c

## Purpose
This file reads, validates, and decodes SPROM/OTP calibration data for BCMA buses. It also supports an architecture-supplied fallback SPROM path for boards where external or on-chip nonvolatile storage is absent or unreadable.

## Important APIs/Data Structures
- `int bcma_arch_register_fallback_sprom(...)`: registers a platform callback that can synthesize `struct ssb_sprom`.
- `int bcma_sprom_get(struct bcma_bus *bus)`: top-level retrieval path used during bus registration.
- Validation helpers `bcma_sprom_crc`, `bcma_sprom_check_crc`, and `bcma_sprom_valid`.
- Extraction macros `SPEX`, `SPEX32`, and `SPEX_ARRAY8` plus `bcma_sprom_extract_r8()`, which copy packed SPROM words into `bus->sprom`.
- Presence/offset helpers `bcma_sprom_ext_available()`, `bcma_sprom_onchip_available()`, and `bcma_sprom_onchip_offset()`.
- Global callback pointer `get_fallback_sprom`.

## Control Flow
- `bcma_sprom_get()` requires an initialized ChipCommon core. It decides whether to read from external SPROM, on-chip OTP, or a registered fallback callback.
- If no external SPROM is present, it checks OTP availability and derives the SPROM byte offset from OTP layout registers; if that still fails, it falls back to the architecture callback.
- Some chips temporarily disable external PA lines before the read and restore them afterward.
- The reader tries several SPROM sizes/revisions in order, allocates a temporary `u16` buffer, reads words from ChipCommon SPROM space, validates CRC and revision, and stops on the first valid image.
- On success it decodes revision-8+ layout fields into `bus->sprom` with `bcma_sprom_extract_r8()`. On failure it emits a warning and retries via the fallback callback.

## Dependencies
- BCMA ChipCommon register access, capabilities, and chip-ID definitions.
- SSB SPROM layout macros and `struct ssb_sprom`.
- Optional platform callback supplied by architecture code.

## Integration Points
- `main.c` calls `bcma_sprom_get()` during `bcma_bus_register()` after early ChipCommon and PCIe init but before full device/core initialization.
- Board-specific code can register `bcma_arch_register_fallback_sprom()` before bus registration.
- Downstream wireless and board drivers consume `bus->sprom` fields populated here.

## Risks
- Support is intentionally limited to SPROM revisions 8 through 11; unsupported but otherwise valid images return `-ENOENT`.
- The revision-8 extraction function is large and highly field-specific, so omissions or outdated layout assumptions would silently populate wrong calibration values.
- Fallback SPROM use is essential on some systems; if no callback is registered, missing SPROM becomes a hard feature loss rather than a transparent fallback.

## Test/Build Signals
- Runtime logs distinguish valid SPROM reads, invalid CRC/revision cases, and fallback usage.
- Successful behavior means `bus->sprom.revision` is set and later board/core initialization has access to board flags, power data, MAC addresses, and antenna configuration.
