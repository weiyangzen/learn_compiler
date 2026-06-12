# Research: sources/linux/drivers/reset/amlogic/reset-meson-audio-arb.c

## Purpose
This file implements the Amlogic Meson audio memory arbiter reset controller. It controls per-client arbitration reset bits plus a general arbiter bit for AXG and SM1 style audio arbiter blocks.

## Important APIs/data structures
`struct meson_audio_arb_data` holds the MMIO base, reset controller device, spinlock, and match data. `struct meson_audio_arb_match_data` describes reset bit arrays and reset count. The reset ops are `meson_audio_arb_assert()`, `meson_audio_arb_deassert()`, and `meson_audio_arb_status()`.

## Control flow
Probe selects match data from OF, maps the register resource, initializes the lock and `reset_controller_dev`, sets the general arbiter enable bit, then registers the controller. Assert/deassert update a mapped reset bit under spinlock. Remove clears the general arbiter bit.

## Dependencies
The driver depends on platform bus probing, MMIO accessors, spinlocks, device tree match data, and the reset-controller framework.

## Integration points
OF compatibles are `amlogic,meson-axg-audio-arb` and `amlogic,meson-sm1-audio-arb`. Consumers reference reset indices that map through the match-specific bit arrays. Registration uses `devm_reset_controller_register()`.

## Risks
The driver trusts reset IDs to index the match bit table via the reset framework's range checks. Incorrect match data can toggle the wrong audio arbiter bit. The general bit is enabled at probe and disabled at remove, so shared ownership with other firmware would be risky.

## Test/build signals
Built by `CONFIG_RESET_MESON_AUDIO_ARB`. Runtime probe requires a matching OF node and one MMIO resource; successful reset registration is the main integration signal.
