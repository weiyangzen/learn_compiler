# Research: sources/linux/drivers/gpu/drm/xe/xe_gsc_proxy.h

## Purpose
`xe_gsc_proxy.h` declares the GSC software proxy interface used by GSC firmware loading and IRQ handling.

## Important APIs and Data Structures
The header exposes lifecycle helpers (`xe_gsc_proxy_init`, `xe_gsc_proxy_start`), readiness checks (`xe_gsc_proxy_init_done`, `xe_gsc_wait_for_proxy_init_done`), and work/interrupt handlers (`xe_gsc_proxy_request_handler`, `xe_gsc_proxy_irq_handler`). It forward-declares `struct xe_gsc`.

## Control Flow
The intended sequence is initialize proxy resources, start the proxy after GSC firmware transfer, handle initial and interrupt-driven proxy requests, and wait for firmware-reported proxy normal state during stop preparation.

## Dependencies
The header only includes `linux/types.h`; concrete MEI, MMIO, component, and buffer dependencies remain in the implementation.

## Integration Points
`xe_gsc.c` depends on this API for GSC init, firmware-load completion, workqueue dispatch, and stop preparation.

## Risks
Callers must not assume proxy support is always present because init may return `-ENODEV` when the MEI proxy component is disabled. Request handling requires a valid initialized `struct xe_gsc.proxy`.

## Test and Build Signals
Compilation verifies the public signatures. Runtime validation is proxy normal-state detection and clean behavior when the MEI proxy component is absent.
