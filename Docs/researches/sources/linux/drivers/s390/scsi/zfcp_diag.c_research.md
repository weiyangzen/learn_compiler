# Research: sources/linux/drivers/s390/scsi/zfcp_diag.c

## Purpose

`zfcp_diag.c` implements adapter diagnostic buffer setup, teardown, publication, and rate-limited refresh. It caches Exchange Config Data and Exchange Port Data results so sysfs or other consumers can read recent hardware diagnostics without forcing a new FSF command on every access.

## Important APIs and Data Structures

The public functions are `zfcp_diag_adapter_setup()`, `zfcp_diag_adapter_free()`, `zfcp_diag_update_xdata()`, `zfcp_diag_update_port_data_buffer()`, `zfcp_diag_update_config_data_buffer()`, and `zfcp_diag_update_buffer_limited()`. Internally, `__zfcp_diag_update_buffer()` serializes refresh work, and `__zfcp_diag_test_buffer_age_isfresh()` implements max-age checks.

The file operates on `struct zfcp_diag_adapter` and `struct zfcp_diag_header` from `zfcp_diag.h`. A static wait queue, `__zfcp_diag_publish_wait`, coordinates threads that race to refresh the same buffer.

## Control Flow

Setup allocates a diagnostics container, initializes each header lock, points header buffers at embedded config and port data storage, sets buffer sizes, and backdates timestamps so the first freshness test fails. Updating captured data takes `access_lock`, rejects timestamps that would move backward, copies the data, records the incomplete flag, and publishes the new timestamp.

`zfcp_diag_update_buffer_limited()` locks the target header, checks freshness, and loops until the buffer is fresh or the current caller performed a refresh. If another thread is already updating, waiters sleep interruptibly and retry when woken. The actual FSF exchange runs without holding the spinlock because it can sleep.

## Dependencies

This file depends on jiffies/time helpers, spinlocks, wait queues, allocation, string copy, and errno values. It calls synchronous FSF helpers from `zfcp_fsf.c`: `zfcp_fsf_exchange_port_data_sync()` and `zfcp_fsf_exchange_config_data_sync()`. It also relies on the FSF handlers to publish the returned data into diagnostic headers.

## Integration Points

ERP setup uses diagnostics during adapter open to replay config and port data into SCSI host attributes when the host is first registered. Sysfs-style readers can call the limited update helper to refresh stale buffers. FSF exchange handlers call `zfcp_diag_update_xdata()` to update cached QTCB bottom data opportunistically even when a request was issued for ERP.

## Risks

The update path deliberately unlocks while running the FSF command, so correctness depends on the `updating` flag and wait queue publication. A missed wakeup or stale `updating` flag would block later readers. `-EAGAIN` has special meaning: synchronous FSF helpers use it for incomplete exchange data, but diagnostics converts it to success while exposing incompleteness through the header flag. Timestamp comparisons must handle jiffies wrap correctly, which is why `time_after_eq()` is used.

## Test and Build Signals

Build signals include successful compilation with sparse-style lock annotations around `__must_hold`. Runtime signals include one updater performing the FSF exchange while concurrent readers wait, stale buffers being refreshed after `max_age`, and incomplete config or port data surfacing through `hdr->incomplete` without returning an error. Fault injection for allocation failure should leave `adapter->diagnostics` unchanged during setup.
