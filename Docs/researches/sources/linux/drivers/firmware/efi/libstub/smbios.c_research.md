# Research: sources/linux/drivers/firmware/efi/libstub/smbios.c

## Purpose

This file provides minimal SMBIOS protocol access for EFI stub code. It can fetch the next SMBIOS record of a requested type and resolve indexed strings from an SMBIOS record.

## Important APIs/Data Structures

- `union efi_smbios_protocol` models the EFI SMBIOS protocol and mixed-mode function pointers.
- `efi_get_smbios_record(u8 type)` locates `EFI_SMBIOS_PROTOCOL_GUID` and calls `get_next()`.
- `__efi_get_smbios_string()` walks the string table after the formatted record.
- The macro `efi_get_smbios_string()` in `efistub.h` wraps field-offset access.

## Control Flow

Record lookup starts from handle `0xfffe`, asks firmware for the next record matching the type, and returns NULL on failure. String lookup starts at the unformatted string area and advances by NUL-terminated strings until it reaches the requested 1-based string index.

## Dependencies

It depends on EFI SMBIOS protocol, string length helpers, and SMBIOS record layouts declared in `efistub.h`.

## Integration Points

x86 Apple quirk code uses this helper to match specific Mac product names. Other stub logic can inspect SMBIOS data before kernel SMBIOS infrastructure is available.

## Risks

SMBIOS strings are firmware-provided and can be malformed; this helper has minimal bounds checking because it trusts the record layout. If firmware lacks the SMBIOS protocol, callers must provide fallbacks, as x86 does with a legacy table parser.

## Test/Build Signals

Runtime signals include correct Apple model detection and no early faults when SMBIOS is absent. Tests should include records with missing strings, type not found, and valid type 1 product names.
