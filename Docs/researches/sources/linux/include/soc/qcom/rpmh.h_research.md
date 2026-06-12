# Research: sources/linux/include/soc/qcom/rpmh.h

## Purpose
This header exposes the Qualcomm RPMh client API for sending resource state requests to the RPM hardware accelerator. It provides synchronous, asynchronous, batched, and invalidation entry points.

## Important APIs/Data Structures
The functions are `rpmh_write()`, `rpmh_write_async()`, `rpmh_write_batch()`, and `rpmh_invalidate()`. They use `enum rpmh_state` and `struct tcs_cmd` from `tcs.h`. Disabled-config stubs return `-ENODEV` for write calls and make invalidate a no-op.

## Control Flow
Clients construct one or more `tcs_cmd` entries with resource address/data and call the appropriate write helper for sleep, wake-only, or active-only state. `rpmh_write()` waits, `rpmh_write_async()` does not wait, and `rpmh_write_batch()` sends command groups with caller-provided counts. `rpmh_invalidate()` clears cached state for a device.

## Dependencies
It includes `<soc/qcom/tcs.h>` for TCS command/state definitions and `<linux/platform_device.h>` for device/platform types. It conditionally compiles against `CONFIG_QCOM_RPMH`.

## Integration Points
It is used by Qualcomm interconnect, regulator, clock, power-domain, and low-power drivers. It often consumes resource addresses resolved by `cmd-db.h` and command payload formats defined in `tcs.h`.

## Risks
Incorrect state selection or command counts can apply resource votes at the wrong power state. Async writes require callers to tolerate deferred completion. Disabled-config stubs must be checked to avoid silently assuming hardware votes were applied.

## Test/Build Signals
Build signals include enabled and disabled RPMh configurations. Runtime signals include successful resource votes, active/sleep/wake behavior, batched command completion, and correct recovery after invalidation.
