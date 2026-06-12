# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_vf.h

## Purpose
Declares GT-level SR-IOV VF APIs for bootstrap, resource discovery, PF connection, runtime access, migration recovery, initialization, and diagnostics.

## Important APIs/data structures
The header exposes reset/bootstrap, config/runtime query, migration event handling, init, recovery query, resource getters, VF MMIO read/write shims, print helpers, GGTT wait, and fixup completion count. It forward-declares GT, register, printer, and GuC firmware version types.

## Control flow
VF initialization and startup code call bootstrap/config/connect/runtime functions in order. Migration event paths call the event handler and wait/query helpers. Register access code uses read/write shims for PF-provided runtime values.

## Dependencies
Implementation depends on GuC MMIO/relay, tile VF helpers, migration infrastructure, and debug printing.

## Integration points
Consumed by VF debugfs, GT init paths, MMIO access paths, migration-aware submit/GT code, and callers needing assigned VF resources.

## Risks
Several getters assert successful handshake/config state. Calling them too early can trip debug assertions or return invalid cached data.

## Test/build signals
Build should validate all declarations match the implementation; runtime debugfs views exercise print helpers.
