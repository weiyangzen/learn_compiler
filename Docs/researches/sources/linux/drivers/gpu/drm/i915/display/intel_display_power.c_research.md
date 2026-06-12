# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_power.c

## Purpose

This file owns the display power-domain framework for i915. It maps caller-visible display power domains to platform power wells, refcounts domain users, coordinates runtime PM wakerefs, handles delayed power-down work, programs display C-state policy, and runs platform display-core suspend/resume sequences.

## Important APIs/Data Structures

- `struct i915_power_domains` stores the lock, per-domain use counts, async put state, DC-state policy, init/disable wakerefs, and the platform `power_wells` array.
- `enum intel_display_power_domain` values come from `intel_display_power.h`; this file provides stringification and domain lookup helpers.
- `intel_display_power_get()`, `intel_display_power_get_if_enabled()`, `intel_display_power_put()`, `intel_display_power_put_async()`, and set-based helpers are the primary public refcount API.
- `intel_power_domains_init()`, `cleanup()`, `init_hw()`, `enable()`, `disable()`, `suspend()`, `resume()`, and `driver_remove()` control lifecycle.
- `gen9_set_dc_state()`, `gen9_enable_dc5()`, `skl_enable_dc6()`, `bxt_enable_dc9()`, and related helpers manage DC5/DC6/DC9/DC3CO requests.
- Port-domain helpers map `enum port` or `enum aux_ch` to DDI lane, DDI IO, AUX IO, legacy USB-C AUX, and TBT AUX domains.

## Control Flow

Initialization sanitizes module options, computes `allowed_dc_mask`, initializes locking and delayed work, and delegates platform power-well topology creation to `intel_display_power_map_init()`. Hardware init disables deep DC state, runs platform-specific display-core bring-up, takes a `POWER_DOMAIN_INIT` reference to keep readout resources alive, optionally takes a second init reference when power wells are disabled by policy, syncs power-well hardware state, and clears the initializing flag.

Power acquisition takes a display runtime PM wakeref, then under `power_domains->lock` either cancels a matching pending async put or increments the target domain and each mapped power well. Release is symmetric: synchronous puts decrement the domain and reverse-order power wells, while async puts leave the last domain reference pending in `async_put_domains[]` and schedule delayed work. The work handler releases first-generation pending domains, handles domains queued while the work ran, and drops raw runtime PM wakerefs in the correct order.

Suspend paths first drop the init reference, optionally keep DMC-managed S0ix resources intact, flush async power-down work, and deinitialize display core for Gen9+ platforms when deeper suspend requires it. Resume reinitializes display core or reacquires the init reference. Late/early suspend wrappers additionally enter or leave DC9/PC8 and apply selected workarounds.

## Dependencies

This file depends on the power-well implementation and topology files, display runtime PM helpers, DMC firmware/wakelock helpers, CDCLK, DBUF, MBUS, combo/SNPS PHY, PCH refclock, pcode, watermark, parent IRQ/PC8, and many MMIO register definitions. It uses kernel mutexes, delayed work, bitmaps, and DRM logging/warnings.

## Integration Points

Display modeset, connector detect, AUX, audio, VGA, and pipe code obtain power-domain references before touching hardware. Debugfs calls `intel_display_power_debug()` for refcount visibility. DMC and PSR code integrate through DC-state notifications and wakelock updates. Platform display initialization calls into CDCLK, DBUF, PHY, PCH reset handshake, and workarounds that must happen while key power wells are forced on.

## Risks

The highest risk is refcount imbalance between domain use counts, power-well counts, runtime PM wakerefs, and async pending masks. The async put path has two pending masks and a raw wakeref handoff, so ordering bugs can either leak power or disable hardware while a caller expects it on. DC-state transitions rely on DMC behavior and synchronous MMIO restore semantics; unsupported platform masks or missing firmware can produce invalid state. Suspend/resume sequencing is platform-specific and can break display access, interrupt handling, or PHY state if reordered.

## Test/Build Signals

Build signals include successful linkage with all exported power APIs and platform helper references. Runtime signals include debugfs power-domain use counts matching active display resources, `CONFIG_DRM_I915_DEBUG_RUNTIME_PM` verification passing without mismatch logs, successful suspend/resume and runtime PM cycles, and DC-state debug messages matching allowed module parameters. Failures typically appear as power-well state mismatch errors, DC state mismatch logs, DBUF power warnings, AUX access timeouts, or wakeref tracking complaints.
