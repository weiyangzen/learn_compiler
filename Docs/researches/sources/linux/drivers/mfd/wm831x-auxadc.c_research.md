# Research: sources/linux/drivers/mfd/wm831x-auxadc.c

## Purpose
This file implements AUXADC conversion support for WM831x PMICs. It gives other WM831x child drivers a simple exported read API while hiding whether conversions complete through the nested AUXADC interrupt or through a polling fallback.

## Important APIs/data structures
`struct wm831x_auxadc_req` tracks one queued interrupt-driven conversion request with a list node, input selector, result value, and completion. The exported functions are `wm831x_auxadc_read()` and `wm831x_auxadc_read_uv()`. `wm831x_auxadc_init()` initializes `auxadc_lock`, `auxadc_pending`, selects `wm831x_auxadc_read_irq` when the parent IRQ is available, installs the threaded AUXADC IRQ handler, and falls back to `wm831x_auxadc_read_polled` otherwise. The implementation relies on `wm831x->auxadc_active`, `wm831x->auxadc_read`, and the register helpers from the WM831x core.

## Control flow
In interrupt mode, a reader allocates a request, appends it to `wm831x->auxadc_pending`, enables the converter if idle, enables the requested source if not already active, starts fastest-rate conversion, drops the lock, and waits up to 500 ms. `wm831x_auxadc_irq()` reads `WM831X_AUXADC_DATA`, derives the source, disables that source, shuts the converter down when no sources remain, and completes all pending requests for that input with the sampled value. In polled mode, the function serializes on `auxadc_lock`, enables the converter, programs exactly one source, starts conversion, sleeps 20 ms, checks and acknowledges `WM831X_AUXADC_DATA_EINT`, reads data, verifies the returned source, then disables the converter. `wm831x_auxadc_read_uv()` scales a raw sample by 1465 to return microvolts.

## Dependencies
The file depends on WM831x core, platform data, IRQ, AUXADC, OTP, and regulator headers for register definitions and input IDs. It uses Linux completions, mutexes, linked lists, `request_threaded_irq()`, and sleep/delay primitives. All hardware access goes through exported WM831x register helpers, so the bus layer and regmap must already be initialized.

## Integration points
`wm831x_device_init()` in the core calls `wm831x_auxadc_init()` after IRQ setup and before MFD children are created. Child devices such as power, regulator, charger, hwmon, or thermal consumers can call the exported read helpers. The interrupt-driven path integrates with `wm831x_irq()` to translate `WM831X_IRQ_AUXADC_DATA` into a Linux IRQ number.

## Risks
The interrupt path dynamically allocates one request per read and relies on IRQ delivery before a 500 ms timeout. If `request_threaded_irq()` fails, the code intentionally falls back to polling, but callers will not know that conversion latency and serialization changed. The polled path forces a single source and may disrupt concurrent conversion assumptions if future code bypasses the exported API. Source decoding has a special case for calibration input, so register field changes would break result validation. Errors while enabling source/converter leave cleanup to the shared `out` path, but hardware state can still depend on which register write failed.

## Test/build signals
Build signals are successful compilation with WM831x core and IRQ support. Runtime signals include successful AUXADC IRQ request when a parent IRQ exists, raw reads returning non-negative values, `wm831x_auxadc_read_uv()` producing scaled voltages, and no timeout/source-mismatch diagnostics during charger or hwmon use. Polling fallback can be exercised on configurations without an IRQ line or with AUXADC IRQ request failure.
