# Research: sources/linux/drivers/net/ethernet/microchip/vcap/vcap_api_debugfs.h

## Purpose
`vcap_api_debugfs.h` declares the debugfs entry points for the VCAP API and provides empty inline stubs when debugfs support is not enabled. It lets drivers call VCAP debugfs setup unconditionally while preserving builds without `CONFIG_DEBUG_FS`.

## Important APIs/Data Structures
- `vcap_port_debugfs(struct device *dev, struct dentry *parent, struct vcap_control *vctrl, struct net_device *ndev)` creates a per-port debugfs file when debugfs is enabled.
- `vcap_debugfs(struct device *dev, struct dentry *parent, struct vcap_control *vctrl)` creates a `vcaps` debugfs directory and per-admin files when debugfs is enabled.
- The fallback `vcap_port_debugfs` stub returns nothing and performs no work.
- The fallback `vcap_debugfs` stub returns `NULL`.

## Control Flow
With `CONFIG_DEBUG_FS`, callers reach the implementations in `vcap_api_debugfs.c`. Without it, calls are compiled to no-op inline functions. This keeps call sites simple and avoids scattering debugfs preprocessor checks through VCAP users.

## Dependencies
- Includes Linux `types.h`, `debugfs.h`, and `netdevice.h`.
- Includes `vcap_api.h` for `struct vcap_control`.
- The real implementation depends on `vcap_api_debugfs.c`, but this header deliberately hides that behind configuration guards.

## Integration Points
- Platform drivers can include this header and register VCAP diagnostics under their own debugfs parent dentry.
- The return value of `vcap_debugfs` allows callers to retain or nest under the created VCAP directory when debugfs exists; callers must tolerate `NULL` when debugfs is disabled or creation fails.
- `vcap_api_debugfs.c` exports the two enabled implementations with `EXPORT_SYMBOL_GPL`.

## Risks
- Callers that assume a non-NULL `vcap_debugfs` result will behave differently on non-debugfs builds.
- The header does not validate `dev`, `parent`, `vctrl`, or `ndev`; invalid inputs are handled, or not, by the implementation path.
- API users should not rely on debugfs being present for functional initialization, because the stubs intentionally remove all side effects.

## Test/Build Signals
- Build coverage comes from both configurations: enabled builds require the implementation symbols, while disabled builds compile through the inline stubs.
- Debugfs KUnit coverage targets the implementation included from `vcap_api_debugfs.c` under `CONFIG_VCAP_KUNIT_TEST`.
- Driver build errors usually indicate mismatches in the `struct vcap_control` or `struct net_device` declarations pulled in by this header.
