# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_ads.h

## Purpose

This header declares the public ADS lifecycle and policy update API for the GuC subsystem. It keeps ADS consumers decoupled from the private layout and helper functions implemented in `xe_guc_ads.c`.

## Important APIs/Data Structures

- `struct xe_guc_ads` is forward-declared; its storage fields live in `xe_guc_ads_types.h`.
- `xe_guc_ads_init()` allocates and sizes the ADS object before full hwconfig is known.
- `xe_guc_ads_init_post_hwconfig()` recalculates dynamic sizes after hwconfig.
- `xe_guc_ads_populate_minimal()` prepares a minimal ADS for early firmware load and hwconfig retrieval.
- `xe_guc_ads_populate()` prepares the full ADS for normal GuC upload.
- `xe_guc_ads_populate_post_load()` performs post-load golden LRC data population.
- `xe_guc_ads_scheduler_policy_toggle_reset()` updates the GuC scheduler reset policy.

## Control Flow

The intended call order is init, minimal populate for early GuC load, post-hwconfig init, full populate for final upload, and post-load populate after default LRCs exist. The policy toggle is a runtime operation that sends updated policy data rather than rebuilding the whole ADS.

## Dependencies

The header only includes Linux types and forward-declares `struct xe_guc_ads`, keeping include overhead low. Implementations depend on GuC, BO, CT, engine, capture, and mapping internals, but callers only need this interface.

## Integration Points

`xe_guc.c` is the primary lifecycle caller. Reset or debug policy code can use the scheduler reset toggle. Capture and engine internals integrate through the implementation rather than through this header.

## Risks

Callers must respect the multi-phase ordering. Calling full populate before post-hwconfig sizing or post-load population before default LRC images exist can publish incomplete data to firmware. The header does not encode these phase constraints in types.

## Test/Build Signals

Build validation checks that lifecycle declarations match the implementation. Runtime validation is indirect: GuC firmware loads successfully with ADS pointers, submission starts, and reset-policy toggles complete through CT.
