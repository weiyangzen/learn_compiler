# Research: sources/linux/security/integrity/platform_certs/load_ipl_s390.c
## Purpose
This s390 loader imports certificates provided by the IPL report into the platform integrity keyring.

## Important APIs/Data Structures
- `load_ipl_certs()` is registered as a `late_initcall`.
- It reads global IPL certificate list address and size values from architecture boot data.
- Each entry is length-prefixed and passed to `add_to_platform_keyring()` with source `IPL:db`.

## Control Flow
At late init, the loader returns immediately if no IPL certificate list address is present. Otherwise it converts the physical address with `__va()`, walks until the end pointer, reads each unsigned length, and imports the following certificate bytes.

## Dependencies
The file depends on s390 `boot_data.h`, integrity platform keyring APIs, and assumptions about the IPL report certificate-list layout.

## Integration Points
It feeds architecture-provided certificates into the same platform keyring used by UEFI/powerpc loaders, allowing integrity appraisal and module verification paths to trust firmware-supplied keys.

## Risks
The loop trusts the architecture-provided length list; malformed lengths could walk past the buffer if earlier boot validation failed. There is no per-entry bounds check beyond the final pointer loop shape.

## Test/Build Signals
Signals include no-op behavior when `ipl_cert_list_addr` is zero and successful platform keyring additions for each IPL certificate on s390 secure boot test systems.
