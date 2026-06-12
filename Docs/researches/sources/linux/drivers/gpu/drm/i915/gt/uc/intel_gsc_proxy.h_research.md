# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_gsc_proxy.h

## Purpose
This header declares the GSC proxy lifecycle, request, and IRQ hooks used by GSC UC code.

## Important APIs/Data Structures
It forward declares `struct intel_gsc_uc` and exposes `intel_gsc_proxy_init()`, `intel_gsc_proxy_fini()`, `intel_gsc_proxy_request_handler()`, and `intel_gsc_proxy_irq_handler()`.

## Control Flow
There is no executable flow. The declarations correspond to initialization/teardown during GSC UC lifetime, worker-side request processing, and interrupt-side scheduling.

## Dependencies
The header requires `u32` from the including environment and the GSC UC type declaration.

## Integration Points
`intel_gsc_uc.c` and GT interrupt handling use this interface to connect firmware load/proxy work with HECI2 interrupt events.

## Risks
Callers must keep IRQ handling lightweight and defer actual proxy exchange to the worker. Init can fail when MEI proxy support is absent, while GSC may still be loaded for power-management purposes.

## Test/Build Signals
Build success confirms prototype consistency. Runtime signals are produced by `intel_gsc_proxy.c`.
