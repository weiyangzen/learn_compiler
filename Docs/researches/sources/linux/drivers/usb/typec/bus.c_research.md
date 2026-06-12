# Research: sources/linux/drivers/usb/typec/bus.c

## Purpose
`bus.c` implements the USB Type-C alternate mode bus. It routes alternate-mode operations between partner, port, and cable plug altmode devices, drives mux/retimer state transitions, and registers altmode drivers on the `typec` bus.

## Important APIs/Data Structures
- Uses internal `struct altmode` from `bus.h` to wrap `struct typec_altmode` with mux, retimer, partner, and cable plug links.
- Exported APIs include `typec_altmode_notify()`, `typec_altmode_enter()`, `typec_altmode_exit()`, `typec_altmode_attention()`, `typec_altmode_vdm()`, cable altmode helpers, `typec_match_altmode()`, and altmode driver registration helpers.
- `typec_bus` supplies `.match`, `.uevent`, `.probe`, and `.remove` callbacks for partner altmode driver binding.
- Helper paths build `typec_mux_state` and `typec_retimer_state` before calling `typec_mux_set()` and `typec_retimer_set()`.

## Control Flow
- Notification first programs retimer/mux state for the port-side altmode, then calls the partner altmode driver's `notify()` operation when present.
- Enter/exit paths validate current active state and peer operations, move the port to `TYPEC_STATE_SAFE`, then call the peer `enter()` or `exit()` callback.
- VDM and Attention helpers resolve the paired altmode and invoke peer callbacks.
- Cable altmode helpers route requests either from plug to port or port to plug based on the parent device type.
- Driver probing creates sysfs links between port and partner altmodes, calls the altmode driver's `probe()`, and removes links on failure or remove.

## Dependencies
- Depends on Type-C class internals from `class.h`, mux internals from `mux.h`, retimer APIs, and PD VDO definitions.
- Assumes altmode devices have correct parentage, device types, and partner links established by `class.c`.
- Uses sysfs links and uevents for userspace visibility and module autoloading.

## Integration Points
- Provides the bus used by Type-C alternate mode drivers under `drivers/usb/typec/altmodes`.
- Provides modalias data `typec:id%04X` based on SVID.
- Integrates negotiated alternate mode configuration with platform muxes and retimers.

## Risks
- Many APIs return success for NULL `adev`, which is convenient for callers but can hide missing state.
- Partner links must be valid before most callbacks; missing links return `-ENODEV`.
- Mux/retimer programming occurs before protocol callbacks, so failures can prevent mode entry/exit.
- Remove path forcibly returns active altmodes to safe state and warns on failure, which can expose driver cleanup ordering issues.

## Test/Build Signals
- Built as part of the Type-C class core and exports GPL symbols for altmode drivers.
- Build validation should catch missing retimer/mux/typec symbols.
- Runtime signals include partner altmode driver autoload, `SVID`, `MODE`, and `MODALIAS` uevents, sysfs `port`/`partner` links, and mux/retimer set callback invocations during mode transitions.
