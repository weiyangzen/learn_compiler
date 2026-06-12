# Research: sources/linux/drivers/gpu/drm/i915/display/intel_pmdemand.h

## Purpose
`intel_pmdemand.h` declares the public PM Demand interface used by i915 display initialization, atomic checking, connector/encoder tracking, DBUF setup, and commit sequencing. It keeps the PM Demand state type opaque while exposing the functions needed by adjacent display subsystems.

## Important APIs and Data Structures
- `struct intel_pmdemand_state` is forward-declared and converted from `struct intel_global_state` by `to_intel_pmdemand_state()`.
- Initialization APIs are `intel_pmdemand_init_early()` and `intel_pmdemand_init()`.
- State and parameter APIs include `intel_pmdemand_init_pmdemand_params()`, `intel_pmdemand_update_port_clock()`, and `intel_pmdemand_update_phys_mask()`.
- Programming and atomic APIs include `intel_pmdemand_program_dbuf()`, `intel_pmdemand_atomic_check()`, `intel_pmdemand_pre_plane_update()`, and `intel_pmdemand_post_plane_update()`.
- Forward declarations cover `enum pipe`, `struct intel_display`, `struct intel_atomic_state`, `struct intel_encoder`, `struct intel_global_state`, and related display-state types.

## Control Flow
Display setup first initializes synchronization primitives, then allocates/registers the PM Demand global object. Atomic check code calls into `intel_pmdemand_atomic_check()` when display state may affect PM firmware demand. Commit code then calls the pre-plane and post-plane update hooks to stage conservative demand values before plane programming and final values after the transition. Connector and CRTC paths update persistent PHY and port-clock bookkeeping through the exposed update helpers.

## Dependencies
The header includes `<linux/types.h>` and uses forward declarations to avoid broad include dependencies. Its implementation requires i915 atomic global state infrastructure, display MMIO, bandwidth, DBUF, CDCLK, connector, and encoder helpers.

## Integration Points
- Display initialization owns `intel_pmdemand_init_early()` and `intel_pmdemand_init()`.
- Modeset/atomic check code uses `intel_pmdemand_atomic_check()`.
- Plane commit sequencing uses the pre/post hooks.
- DBUF init code can call `intel_pmdemand_program_dbuf()`.
- Encoder and connector state transitions can update combo PHY tracking and port clocks.

## Risks
The declaration for `intel_pmdemand_update_phys_mask()` names the boolean parameter `clear_bit`, while the implementation treats it as `set_bit`; callers need to follow the implementation semantics to avoid inverted PHY tracking. Since the state object is opaque, all mutation must pass through the implementation's locking and atomic-state rules. These APIs are no-ops on older display versions in the implementation, so callers should not rely on side effects before display version 14.

## Test and Build Signals
Compile coverage should catch signature drift with display initialization, atomic check, and commit code. Runtime validation is through the `.c` behavior: PM Demand register updates should occur only on supported display versions and only when related global states or connector/port-clock state changes.
