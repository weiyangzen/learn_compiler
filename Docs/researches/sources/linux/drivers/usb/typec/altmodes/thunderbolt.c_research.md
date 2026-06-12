# Research: sources/linux/drivers/usb/typec/altmodes/thunderbolt.c

## Purpose
This file implements the Thunderbolt3 USB Type-C Alternate Mode driver. It discovers cable plug altmodes, builds the Thunderbolt Enter Mode VDO, orders SOP-prime/SOP-double-prime/port entry and exit, notifies modal state, and registers with the Type-C altmode bus.

## Important APIs/Data Structures
- `enum tbt_state` tracks idle, SOP-prime enter, SOP-double-prime enter, port enter, port exit, and reverse-order plug exits.
- `struct tbt_altmode` stores state, cable reference, port altmode, plug altmodes, computed `enter_vdo`, work item, and lock.
- Type-C ops: `tbt_altmode_vdm()` and `tbt_altmode_activate()`.
- Cable ops: `tbt_cable_altmode_vdm()`.
- `tbt_ready()` obtains the e-marked cable, discovers plug altmodes, assigns cable ops, and composes the Thunderbolt Enter Mode VDO from port/cable capabilities.

## Control Flow
Probe allocates state, installs ops, and if mode selection is automatic and `tbt_ready()` succeeds, schedules ordered entry. Entry proceeds through SOP-prime, SOP-double-prime, then port, falling back to direct port entry if plug entry fails. VDM callbacks handle ACK/NAK responses and schedule the next state. On successful port Enter Mode ACK, the driver notifies Type-C with `typec_thunderbolt_data`; exit runs in reverse order. Remove releases plug and cable references.

## Dependencies
- Uses Type-C altmode, cable, and Thunderbolt VDO helper APIs.
- Uses USB PD VDO command helpers, mutexes, workqueues, lockdep assertions, and module registration.
- Depends on `USB_TYPEC_TBT_SID` matching from Type-C IDs.

## Integration Points
- Registered as `typec-thunderbolt` for `USB_TYPEC_TBT_SID`.
- Interacts with Type-C cable/plug altmode objects via `typec_altmode_get_plug()`, `typec_cable_get()`, and cable VDM ops.
- Notifies Type-C mode users with modal state and Thunderbolt data after port entry.

## Risks
- Thunderbolt requires cable information; systems lacking SOP-prime/SOP-double-prime support are accepted but rely on port-driver ordering.
- Entry/exit ordering is protocol-sensitive; wrong ordering can leave cable or port altmodes active incorrectly.
- Reference handling for plug and cable objects must stay paired on fallback/remove.
- Work state and VDM callbacks are serialized by mutex; missing `-EBUSY` handling can race mode transitions.

## Test/Build Signals
- Build should produce `typec_thunderbolt` when `CONFIG_TYPEC_TBT_ALTMODE` is enabled.
- Runtime validation includes automatic and manual activation, passive and active cables, SOP-prime/SOP-double-prime availability, Enter Mode refusal, reverse-order exit, and clean remove reference release.
