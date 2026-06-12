# Research: sources/linux/drivers/firmware/cirrus/test/cs_dsp_test_callbacks.c

## Purpose

This file validates the `cs_dsp_client_ops` callback contract. It checks that `cs_dsp` invokes client callbacks at the right lifecycle moments, passes the expected `struct cs_dsp` or `struct cs_dsp_coeff_ctl` pointers, and safely does nothing when callback tables are empty or absent. It also covers watchdog-notification hooks for both ADSP2v2 and Halo implementations.

Unlike the bin-loading files, the central question here is not data placement in DSP memory. It is whether the public observer interface around control creation/removal, run/stop transitions, and watchdog expiry behaves consistently across DSP families and WMFW format generations.

## Important APIs And Data Structures

- `struct cs_dsp_test_local`
  Stores the WMFW builder plus counters and captured pointers for every callback type under test.
- `struct cs_dsp_callbacks_test_param`
  Parameter block selecting the callback table (`ops`) and a human-readable case name.
- `struct cs_dsp_client_ops`
  The callback vtable under test. This file defines both a fully populated instance and an empty instance.
- `mock_coeff_template`
  Shared control descriptor template used when building fake coefficient controls in the mock WMFW metadata.
- `passed_ctl[16]` and `passed_dsp`
  Capture the actual pointers passed back through callback invocations so the tests can compare ordering and identity.
- `cs_dsp_adsp2_bus_error()` and `cs_dsp_halo_wdt_expire()`
  Integration hooks used to trigger watchdog callbacks.

The file defines one callback implementation per `cs_dsp_client_ops` slot. Each implementation fetches the active KUnit test context, records the received object pointer, and increments the corresponding counter in `struct cs_dsp_test_local`.

## Control Flow

Initialization is centralized in `cs_dsp_callbacks_test_common_init()`:

1. Allocate `struct cs_dsp_test` and local callback-tracking state.
2. Register and retain a fake `struct device`.
3. Initialize the mock regmap.
4. Build a one-algorithm XM header and write it directly into the mock regmap so the WMFW does not need to provide XM separately at runtime.
5. Create a WMFW builder and add an XM data block anyway so the generated firmware remains structurally valid.
6. Install the callback table selected by `test->param_value` into `dsp->client_ops`.
7. Initialize the target DSP with `cs_dsp_adsp2_init()` or `cs_dsp_halo_init()`.
8. Register `cs_dsp_remove()` as cleanup.

The test bodies then cover four behavioral areas:

- Run/stop lifecycle:
  `cs_dsp_test_run_stop_callbacks()` powers up the DSP, calls `cs_dsp_run()`, then `cs_dsp_stop()`, and repeats the cycle. It verifies pre-run and post-run counts increment around each run, pre-stop and post-stop counts increment around each stop, and the passed DSP pointer matches the active `priv->dsp`.
- Control add/remove callbacks:
  `cs_dsp_test_ctl_v1_callbacks()` and `cs_dsp_test_ctl_v2_callbacks()` build mock coefficient descriptors into WMFW algorithm-info blocks, power up the DSP, and verify that control-add callbacks fire once per created control. They then call `cs_dsp_remove()` and verify symmetric control-remove callbacks. The v1/v2 split reflects different WMFW/control metadata expectations between older ADSP2 firmware and newer formats.
- No-callback behavior:
  `cs_dsp_test_no_callbacks()` runs a normal power-up, run, stop, and remove sequence using either an empty ops table or `NULL`. All counters must remain zero.
- Watchdog notification:
  `cs_dsp_test_adsp2v2_watchdog_callback()` sets the ADSP2 watchdog timeout status bit in mocked hardware registers and then calls `cs_dsp_adsp2_bus_error()`.
  `cs_dsp_test_halo_watchdog_callback()` directly calls `cs_dsp_halo_wdt_expire()`.
  Companion `*_no_callbacks` tests ensure those events do not cause crashes or counter increments when no watchdog callback is installed.

The suite layout reflects firmware and hardware differences:

- Halo uses WMFW v3-style control metadata and has its own watchdog-expiry path.
- ADSP2 v2 32-bit uses WMFW v2-style control metadata and supports watchdog callback testing.
- ADSP2 v1 32-bit reuses the WMFW v2-style callback tests but does not get watchdog cases.
- ADSP2 16-bit uses WMFW v1-style control metadata and no watchdog cases.

## Dependencies

- KUnit core and bug/test helpers.
- `cs_dsp` public/private headers.
- Cirrus mock utilities for regmap setup, XM-header creation, and WMFW control metadata generation.
- `wmfw.h` constants defining memory types and control flags.
- Kernel list helpers indirectly through `priv->dsp->ctl_list`.
- `regmap` for setting the ADSP2 watchdog status bit in mocked hardware state.

This file assumes the mock WMFW-control descriptor builders mirror the production control-discovery logic closely enough that callback counts and ordering have meaning.

## Integration Points

- Exercises public lifecycle APIs: `cs_dsp_power_up()`, `cs_dsp_run()`, `cs_dsp_stop()`, and `cs_dsp_remove()`.
- Validates how control enumeration in firmware metadata populates `dsp->ctl_list` and surfaces through client callbacks.
- Connects ADSP2 interrupt/error handling (`cs_dsp_adsp2_bus_error()`) to user-visible watchdog notifications.
- Connects Halo watchdog-expiry handling (`cs_dsp_halo_wdt_expire()`) to the same callback surface.
- Uses actual `dsp->client_ops` installation rather than mocks around individual call sites, so the tests observe the contract at the integration boundary seen by drivers.

## Risks

- The tests verify callback counts and pointer identity, but not exact temporal sequencing beyond the coarse before/after counts. If ordering between multiple callbacks changes internally without affecting totals, some regressions may escape.
- `passed_ctl[16]` fixes the maximum number of tracked controls for these cases. Expanding control-count scenarios would require updating the harness.
- The file depends on the current ordering of controls in `dsp->ctl_list` when comparing captured pointers with `list_for_each_entry_reverse(...)`.
- ADSP2 watchdog coverage is limited to rev 2 32-bit initialization. If watchdog behavior differs on other revisions, that is outside this file’s scope.

## Test And Build Signals

- Registered as six KUnit suites:
  `cs_dsp_callbacks_halo`,
  `cs_dsp_callbacks_adsp2v2_32bit_wmfwv2`,
  `cs_dsp_callbacks_adsp2v1_32bit_wmfwv2`,
  `cs_dsp_callbacks_adsp2_16bit_wmfwv1`,
  `cs_dsp_watchdog_adsp2v2_32bit`,
  `cs_dsp_watchdog_halo`.
- Parameterization distinguishes full callback coverage from empty/`NULL` callback tables, which provides a clear regression signal for both positive and no-op behavior.
- The split between `cs_dsp_test_ctl_v1_callbacks()` and `cs_dsp_test_ctl_v2_callbacks()` is a build/test clue that control-discovery format differences matter and are intentionally exercised.
- Manual `kunit_remove_action(..., _cs_dsp_remove_wrapper, ...)` calls after explicit `cs_dsp_remove()` are a signal that cleanup behavior is part of the scenario and double-remove must be avoided in the harness.
