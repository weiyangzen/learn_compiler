# Research: sources/linux/drivers/gpu/drm/bridge/panel.c

## Purpose
This file implements the DRM panel bridge helper. It wraps a `struct drm_panel` as a `struct drm_bridge`, optionally creates a connector for legacy attach paths, forwards panel prepare/enable/disable/unprepare in atomic bridge callbacks, exposes mode probing/debugfs, and provides managed helpers for device-managed and DRM-managed bridge lifetime.

## Important APIs/Data Structures
- `struct panel_bridge` contains the DRM bridge, optional connector, wrapped panel, and connector type.
- `panel_bridge_bridge_funcs` implements attach/detach, atomic panel power callbacks, mode retrieval, state helpers, bus format propagation, and debugfs.
- Exported helpers include `drm_bridge_is_panel()`, `drm_panel_bridge_add()`, `drm_panel_bridge_add_typed()`, `drm_panel_bridge_remove()`, `drm_panel_bridge_set_orientation()`, `devm_drm_panel_bridge_add()`, `devm_drm_panel_bridge_add_typed()`, `drmm_panel_bridge_add()`, `drm_panel_bridge_connector()`, `devm_drm_of_get_bridge()`, and `drmm_of_get_bridge()`.
- Connector funcs and helper funcs are private to the wrapper and call `drm_panel_get_modes()`.

## Control Flow
Bridge creation allocates `panel_bridge`, validates panel/connector type, stores the panel, sets bridge OF node/type/ops/pre-enable ordering, and registers the bridge. Attach is a no-op when `DRM_BRIDGE_ATTACH_NO_CONNECTOR` is set; otherwise it initializes a connector, sets orientation from the panel, attaches it to the encoder, and registers it if the DRM device is already registered.

Atomic pre-enable prepares the panel unless the transition is self-refresh only. Atomic enable enables the panel; atomic disable disables it; atomic post-disable unprepares it, with corresponding self-refresh checks. Remove unregisters the bridge and releases devm-allocated bridge storage. OF helpers find a downstream panel or bridge and wrap panels automatically.

## Dependencies
- Kernel subsystems: DRM bridge, connector, encoder, atomic helpers, managed DRM resources, debugfs, DRM OF helpers, DRM panel, probe helpers.
- `CONFIG_OF` gates the OF bridge lookup helpers.
- Kconfig symbol is `CONFIG_DRM_PANEL_BRIDGE`; this helper is selected by many bridge drivers.

## Integration Points
- Many bridge drivers use this file indirectly through `devm_drm_panel_bridge_add()`, `devm_drm_of_get_bridge()`, or `drmm_of_get_bridge()`.
- Panel orientation is propagated to connectors during attach.
- Panel debugfs hooks are nested under a `panel` debugfs directory for the bridge.
- The bridge advertises `DRM_BRIDGE_OP_MODES` and uses `drm_atomic_helper_bridge_propagate_bus_fmt`.

## Risks
- Lifetime is historically awkward: comments note connector cleanup and bridge allocation would be simpler with full DRM-managed allocation.
- `drm_panel_bridge_set_orientation()` assumes the input bridge is a panel bridge and does not validate with `drm_bridge_is_panel()`.
- Connector creation path must handle DRM device already registered vs not registered.
- Deprecated typed helpers remain necessary for drivers whose panels do not report a connector type.

## Test/Build Signals
- Build with `CONFIG_DRM_PANEL_BRIDGE`, DRM panel, bridge, connector, atomic helpers, and optional OF.
- Tests should cover no-connector attach, connector-creating attach, panel mode propagation, orientation propagation, self-refresh transitions, managed release paths, and OF lookup returning either an existing bridge or a wrapped panel.
