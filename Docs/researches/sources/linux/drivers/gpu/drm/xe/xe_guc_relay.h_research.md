# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_relay.h

## Purpose
Declares the GuC relay API for SR-IOV PF/VF communication.

## Important APIs/Data Structures
- `xe_guc_relay_init()`
- `xe_guc_relay_send_to_pf()`
- `xe_guc_relay_process_guc2vf()`
- Under `CONFIG_PCI_IOV`, `xe_guc_relay_send_to_vf()` and `xe_guc_relay_process_guc2pf()`.
- Without `CONFIG_PCI_IOV`, PF-specific helpers are inline stubs returning `-ENODEV`.

## Control Flow
No executable flow except fallback inline stubs. The API distinguishes VF-to-PF and PF-to-VF direction and separates outbound send paths from inbound GuC notification processing.

## Dependencies
Includes Linux types and errno definitions, and forward declares `struct xe_guc_relay`. The implementation supplies SR-IOV and GuC CT dependencies.

## Integration Points
Used by GuC CT dispatch, SR-IOV PF service code, and VF/PF callers needing cross-function communication through GuC.

## Risks
PF-specific APIs are only available when PCI IOV is configured; callers must handle `-ENODEV` stubs. Directional misuse is asserted in the implementation but not encoded in the type system.

## Test/Build Signals
Build variants with and without `CONFIG_PCI_IOV` validate both real declarations and stubs. KUnit relay tests and SR-IOV runtime traffic validate behavior.
