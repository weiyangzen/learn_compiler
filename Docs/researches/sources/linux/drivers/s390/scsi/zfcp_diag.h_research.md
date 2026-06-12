# Research: sources/linux/drivers/s390/scsi/zfcp_diag.h

## Purpose

`zfcp_diag.h` declares the zfcp diagnostic cache interface and the data containers used to store adapter-level diagnostic snapshots. It gives the rest of the driver a common way to refresh and read Exchange Config Data and Exchange Port Data.

## Important APIs and Data Structures

`struct zfcp_diag_header` contains the per-buffer spinlock, `updating` and `incomplete` flags, timestamp, buffer pointer, and buffer size. `struct zfcp_diag_adapter` stores a `max_age` value and two embedded buffers: `port_data` for `struct fsf_qtcb_bottom_port` and `config_data` for `struct fsf_qtcb_bottom_config`.

The exported functions are setup/free helpers, `zfcp_diag_update_xdata()`, specific update functions for config and port data, and the generic `zfcp_diag_update_buffer_limited()` helper. `zfcp_diag_update_buffer_func` is the callback type used by the rate-limited updater. `zfcp_diag_support_sfp()` checks the adapter feature bit for SFP data reporting.

## Control Flow

The header defines the metadata needed for the implementation to lock a diagnostic buffer, decide whether it is stale, mark it as being updated, and copy fresh FSF data into the buffer. Consumers pass a header and an update callback to the limited update helper, which performs synchronization and age checks in `zfcp_diag.c`.

## Dependencies

The file depends on Linux spinlocks, `zfcp_fsf.h` for QTCB bottom structures and feature bits, and `zfcp_def.h` for `struct zfcp_adapter`. The inline SFP helper depends on `adapter->adapter_features` and `FSF_FEATURE_REPORT_SFP_DATA`.

## Integration Points

The diagnostics pointer is embedded in `struct zfcp_adapter`. FSF exchange handlers update the diagnostic buffers. ERP reads cached diagnostics when registering the SCSI host after an initial adapter exchange. User-visible diagnostic accessors elsewhere in the driver can use these declarations to request bounded refreshes.

## Risks

`struct zfcp_diag_header` uses bitfields for flags, so updates must remain under `access_lock` to avoid torn or stale observations. Buffer size and pointer must match the embedded storage type; a mismatch would turn `memcpy()` publication into memory corruption. Feature checks such as `zfcp_diag_support_sfp()` are only valid after Exchange Config Data has populated adapter feature bits.

## Test and Build Signals

Build signals include successful resolution of FSF bottom types and adapter fields across the include graph. Runtime signals include diagnostics allocation during adapter setup, successful limited refresh of config and port data, correct incomplete flag handling, and correct SFP feature gating after adapter features are known.
