# Research: sources/linux/drivers/net/wireless/ath/wil6210/wil_platform.c

## Purpose

`wil_platform.c` is the default stub implementation of the wil6210 platform abstraction. It provides module init/exit hooks and a minimal `wil_platform_init()` that validates the operation table and returns a non-NULL handle without installing platform-specific behavior.

## Important APIs and Data Structures

- `wil_platform_modinit()` returns success and performs no work.
- `wil_platform_modexit()` performs no cleanup.
- `wil_platform_init()` accepts a `struct device`, caller-owned `struct wil_platform_ops`, optional `struct wil_platform_rops`, and wil driver handle. In this stub it only checks `ops` and returns `ops` as an opaque non-NULL handle.
- `struct wil_platform_ops` and `struct wil_platform_rops` are defined in `wil_platform.h`.

## Control Flow

Driver startup can call `wil_platform_modinit()` and then `wil_platform_init()`. If `ops` is NULL, the function logs an error on the device and returns NULL. Otherwise, no callbacks are filled and no platform driver is contacted; the returned handle is just the `ops` pointer. Module exit is a no-op.

## Dependencies

The file includes `<linux/device.h>` for `struct device` and `dev_err()`, plus `wil_platform.h` for the platform API types and prototypes. It does not include `wil6210.h` and does not inspect driver private state.

## Integration Points

- `struct wil6210_priv` stores `platform_handle`, `platform_ops`, and platform capability bits declared in `wil6210.h`; this file supplies the default initializer for that storage.
- Any board/vendor-specific platform module would replace or extend this stub behavior by filling `struct wil_platform_ops` callbacks such as bus request, suspend/resume, notify, capabilities, and feature setting.
- Crash recovery integration can use `struct wil_platform_rops`, but the stub ignores it.

## Risks

- Because no callbacks are populated, callers must tolerate NULL function pointers in `platform_ops` or check capabilities before invoking platform services.
- Returning `ops` as a fake handle is useful for non-NULL checks but does not represent an initialized external platform object.
- The `rops` and `wil_handle` arguments are ignored, so platform ramdump/recovery callbacks are unavailable in this implementation.

## Test and Build Signals

- Build should confirm the stub satisfies the prototypes declared in `wil_platform.h`.
- Basic tests should call `wil_platform_init()` with NULL and non-NULL `ops` and verify NULL/error versus non-NULL return.
- Integration tests on systems requiring external clock, suspend radio-on, or platform ramdump support must ensure a real platform implementation is present instead of relying on this stub.
