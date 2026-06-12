# Research: sources/linux/drivers/usb/cdns3/host-export.h

## Purpose
`host-export.h` exposes the Cadence host role initializer to shared core code while preserving buildability when host support is disabled.

## Important APIs/Data Structures
The single API is `cdns_host_init(struct cdns *cdns)`. If `CONFIG_USB_CDNS_HOST` is enabled it is declared as an external function; otherwise a static inline stub returns `-ENXIO`. A disabled `cdns_host_exit` no-op stub is also provided for callers that may need it in non-host builds.

## Control Flow
Compile-time configuration selects the real host initializer or a no-host stub. `core.c` calls `cdns_host_init` only when host or OTG mode is needed and reports failure if host role registration is required.

## Dependencies
The header needs `struct cdns` from `core.h` in including files. The real implementation is in `host.c` and depends on xHCI platform integration.

## Integration Points
`core.c` includes this header during role initialization. The returned role driver becomes `roles[USB_ROLE_HOST]` and is later started or stopped by the core role-switch helpers.

## Risks
Kconfig naming must match the host object build. If host mode is requested while this header resolves to a stub, probe fails with `-ENXIO`. Because this is only a compile-time bridge, it cannot validate that xHCI resources or IRQs were populated correctly.

## Test/Build Signals
Compile success with host enabled and disabled is the main signal. Runtime signals are successful host role registration and xHCI child creation when enabled, or deterministic `Host initialization failed` when a platform requests host without host support.
