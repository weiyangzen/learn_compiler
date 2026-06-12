# Research: sources/linux/drivers/platform/x86/amd/wbrf.c

## Purpose

`wbrf.c` implements AMD ACPI Wi-Fi Band RFI mitigation support. It lets producer drivers publish active frequency bands through an ACPI `_DSM`, lets consumer drivers retrieve those bands, and provides a blocking notifier chain so consumers can respond when the active band list changes.

## Important APIs/Data Structures

- `acpi_amd_wbrf_add_remove()` records added or removed frequency ranges and broadcasts `WBRF_CHANGED`.
- `acpi_amd_wbrf_supported_producer()` and `acpi_amd_wbrf_supported_consumer()` check ACPI `_DSM` support for record and retrieve functions.
- `amd_wbrf_retrieve_freq_band()` retrieves the active range list into `struct wbrf_ranges_in_out`.
- `amd_wbrf_register_notifier()` and `amd_wbrf_unregister_notifier()` manage the blocking notifier chain.
- `struct amd_wbrf_ranges_out` is a packed ACPI return-layout wrapper with `num_of_ranges` and `band_list`.
- `wifi_acpi_dsm_guid` identifies the WBRF `_DSM` contract.

## Control Flow

Producer updates call `acpi_amd_wbrf_add_remove()`, which requires an ACPI companion, validates the input range list in `wbrf_record()`, builds an ACPI package containing range count, action, and start/end pairs, and invokes function `WBRF_RECORD`. If ACPI returns integer zero, the notifier chain is called with `WBRF_CHANGED`.

Consumers first check support with `acpi_amd_wbrf_supported_consumer()`, register a notifier block, then call `amd_wbrf_retrieve_freq_band()` on notifications or startup. Retrieval invokes function `WBRF_RETRIEVE`, validates that the returned buffer is at least four bytes and no larger than the packed local output structure, copies the returned bytes, and mirrors the range list into the caller-provided output.

## Dependencies

The file depends on ACPI `_DSM` evaluation, `linux/acpi_amd_wbrf.h` for public structs/constants such as `struct freq_band_range`, `MAX_NUM_OF_WBRF_RANGES`, `struct wbrf_ranges_in_out`, and notifier event IDs, plus the blocking notifier infrastructure.

## Integration Points

The exported GPL symbols are the integration surface for producers such as Wi-Fi drivers and consumers such as GPU/display drivers. ACPI firmware is the authoritative cache and coordination point. The notifier chain is local to this module and only tells consumers to retrieve updated ranges; it does not pass range data directly.

## Risks

`wbrf_record()` requires `num_of_ranges` to match nonzero start/end entries; callers that leave sparse or stale entries can receive `-EINVAL`. Retrieval copies a variable-length ACPI buffer into a packed local structure after size checks, but it does not separately validate that `num_of_ranges` is consistent with buffer length. Producer notification only happens after a successful ACPI record call, so firmware failures silently prevent consumers from seeing updates. The ACPI return object type is assumed to be a buffer in the retrieve path before reading `obj->buffer.length`; unexpected object types would be hazardous if firmware violates the contract.

## Test/Build Signals

Build signals include successful export of the five GPL symbols and availability of `linux/acpi_amd_wbrf.h`. Runtime tests should cover producer/consumer support checks against `_DSM` bitmasks, add/remove validation with empty and populated ranges, notifier delivery after successful records, and retrieve behavior for zero-entry, one-entry, and oversized ACPI buffers.
