# Research: sources/linux/drivers/net/wireless/ath/ath12k/acpi.c

## Purpose
`acpi.c` implements ath12k ACPI DSM support. It reads platform-provided DSM data, validates table sizes and version/enable fields, stores ACPI feature state in `ab->acpi`, installs a DSM notify handler, sends supported regulatory/power data to firmware through WMI BIOS commands, and extracts ACPI-provided BDF variant names.

## Important APIs/Data Structures
- `ath12k_acpi_start()` initializes ACPI state, reads supported DSM function bitmap, fetches optional DSM payloads, derives enable flags, and installs ACPI notify handling.
- `ath12k_acpi_stop()` removes the notify handler and clears `ab->acpi`.
- `ath12k_acpi_set_dsm_func()` sends enabled DSM-derived data to firmware: TAS config/data, BIOS SAR/GEO, CCA threshold, and band-edge channel power.
- `ath12k_acpi_check_bdf_variant_name()` copies the BDF variant suffix from the ACPI BDF string into `ab->qmi.target.bdf_ext`.
- `ath12k_acpi_dsm_get_data()` is the central DSM evaluator and parser for integer, string, and buffer return types.
- Notify flow is handled by `ath12k_acpi_dsm_notify()`, which refreshes TAS data and, if enabled, BIOS SAR data.

## Control Flow
Startup clears all ACPI booleans, exits early when hardware has no ACPI GUID, reads DSM supported functions, and conditionally fetches each supported function. Disable flags can set `acpi_disable_11be` and `acpi_disable_rfkill`; BDF data enables BDF extension; TAS is enabled only when TAS config exists and TAS data has the expected version/enable bytes; BIOS SAR/GEO is enabled only when both BIOS SAR and GEO are valid and TAS is not enabled; CCA and band-edge data use their own version/enable fields. Finally, the code installs an ACPI device notify handler and marks ACPI started.

DSM parsing validates exact buffer lengths for every fixed table before copying into `ab->acpi`. Later, `ath12k_acpi_set_dsm_func()` sends enabled data to firmware with the appropriate WMI BIOS parameter type. On notify, the code refreshes mutable TAS data and BIOS SAR power limits and sends updates to firmware.

## Dependencies
The file includes `core.h`, `acpi.h`, and `debug.h`. It depends on Linux ACPI APIs (`ACPI_HANDLE`, `acpi_evaluate_dsm`, notify handler install/remove), hardware parameters containing `acpi_guid`, WMI BIOS command helpers, QMI target BDF storage, and the ACPI layout constants from `acpi.h`.

## Integration Points
- Firmware integration goes through WMI helpers such as `ath12k_wmi_set_bios_cmd()`, `ath12k_wmi_set_bios_sar_cmd()`, and `ath12k_wmi_set_bios_geo_cmd()`.
- QMI/firmware file selection can consume the ACPI BDF extension copied by `ath12k_acpi_check_bdf_variant_name()`.
- Runtime policy can query `ath12k_acpi_get_disable_rfkill()` and `ath12k_acpi_get_disable_11be()`.
- `Makefile` compiles this file when `CONFIG_ACPI` is enabled; `acpi.h` provides stubs otherwise.

## Risks
- DSM object type/length handling is strict; firmware/platform table changes require coordinated constant updates.
- The BDF string copy path validates `obj->string.length` but copies using `obj->buffer.length`, which is suspicious because the object is a string in that branch.
- `ath12k_acpi_dsm_notify()` treats `event == ATH12K_ACPI_NOTIFY_EVENT` as unknown and returns; if the named constant is intended as the valid update event, notify behavior may be inverted.
- ACPI state is zeroed on stop, so callers must not query cached ACPI flags after stop.
- TAS and BIOS SAR are mutually constrained: BIOS SAR is disabled when TAS is enabled, which is policy-sensitive.

## Test/Build Signals
- Build signal is `CONFIG_ACPI=y` with ath12k enabled; `CONFIG_ACPI=n` should use stubs from `acpi.h`.
- Runtime signals include successful DSM function bitmap parsing, no invalid-size warnings, ACPI notify handler installation, WMI BIOS command success, expected BDF extension in QMI target data, and correct disable flags for rfkill/11be.
- Regression signals include `acpi_evaluate_dsm()` failures, invalid DSM size warnings, WMI BIOS command errors, or missing ACPI notify cleanup.
