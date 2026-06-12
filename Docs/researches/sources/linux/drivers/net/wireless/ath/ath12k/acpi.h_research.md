# Research: sources/linux/drivers/net/wireless/ath/ath12k/acpi.h

## Purpose
`acpi.h` defines ath12k ACPI DSM function IDs, feature-bit masks, data sizes, table offsets, validation constants, and public ACPI helper declarations. It also provides inline stubs when ACPI is disabled.

## Important APIs/Data Structures
- DSM function IDs cover supported-functions bitmap, disable flags, BDF extension, BIOS SAR, GEO offset, CCA, TAS config/data, and band-edge channel power.
- Feature-bit macros map supported DSM bits to the functions consumed by `acpi.c`.
- Size and offset macros define the exact ACPI buffer layouts for TAS, BIOS SAR, GEO offset, CCA threshold, and band-edge data.
- Public functions are `ath12k_acpi_start()`, `ath12k_acpi_stop()`, disable-flag getters, `ath12k_acpi_set_dsm_func()`, and `ath12k_acpi_check_bdf_variant_name()`.
- When `CONFIG_ACPI` is off, stubs return success or false and perform no operation.

## Control Flow
The header has compile-time control flow through `#ifdef CONFIG_ACPI`. Real ACPI functions are declared only for ACPI builds; otherwise call sites compile against no-op stubs. Runtime parsing and WMI updates are implemented in `acpi.c` using the constants defined here.

## Dependencies
The header includes `<linux/acpi.h>` and depends on `struct ath12k_base` being visible or forward-declared by users. It also assumes the `ab->acpi` storage layout in core state matches the table sizes and fields described by these macros.

## Integration Points
- `acpi.c` is the direct implementation consumer.
- Core/firmware setup can call `ath12k_acpi_start()` before sending DSM-derived values to firmware with `ath12k_acpi_set_dsm_func()`.
- QMI BDF selection can call `ath12k_acpi_check_bdf_variant_name()`.
- Policy code can query rfkill and 11be disable flags through the getters without needing ACPI parsing details.

## Risks
- Constants encode firmware/platform ABI. A one-byte offset or length mismatch can reject valid firmware tables or send malformed power-limit data.
- `ATH12K_ACPI_CHEK_BIT_VALID` has a misspelled name that is harmless technically but easy to duplicate incorrectly.
- Stubs hide ACPI absence behind success returns, so callers must use feature flags rather than assuming ACPI data was loaded.
- Disable-flag polarity is subtle, especially for rfkill where `acpi.c` enables `acpi_disable_rfkill` when the disable bit is not present.

## Test/Build Signals
- Compile both `CONFIG_ACPI=y` and `CONFIG_ACPI=n` configurations to cover real declarations and stubs.
- Runtime validation comes from successful DSM table parsing, expected WMI BIOS parameter sends, BDF extension propagation, and correct behavior of the disable-flag getters.
