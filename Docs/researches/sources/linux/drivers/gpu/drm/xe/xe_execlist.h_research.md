# Research: sources/linux/drivers/gpu/drm/xe/xe_execlist.h

## Purpose
`xe_execlist.h` exposes the execlist backend initialization and per-engine port management API.

## Important APIs/data structures
The APIs are `xe_execlist_init(struct xe_gt *gt)`, `xe_execlist_port_create(struct xe_device *xe, struct xe_hw_engine *hwe)`, and `xe_execlist_port_destroy(struct xe_execlist_port *port)`. The macro `xe_execlist_port_assert_held(port)` wraps a lockdep assertion on the port spinlock.

## Control flow
No substantial control flow exists in the header. The lock assertion macro is used by implementation helpers that manipulate port active lists and running queue state.

## Dependencies
It includes `xe_execlist_types.h` and forward-declares device and GT types. The port-create prototype uses `struct xe_hw_engine` through included/visible type declarations.

## Integration points
GT/backend setup calls `xe_execlist_init()`. Hardware-engine setup can create/destroy execlist ports when GuC submission is disabled.

## Risks
Port users must hold the spinlock for state transitions checked by the assertion macro. The backend is only valid when `xe_device_uc_enabled()` is false.

## Test/build signals
Build coverage is backend setup and port users. Runtime coverage is execlist fallback initialization and lockdep checks around port state.
