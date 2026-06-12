# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_migrate_types.h

## Purpose
`intel_migrate_types.h` defines the persistent GT migration state container.

## Important APIs/Data Structures
- `struct intel_migrate` contains the pinned `struct intel_context *context` used as the root migration context and owner of the shared migration VM.

## Control Flow
There is no executable flow. `intel_migrate_init()` fills `context`, operation helpers borrow or create contexts from it, and `intel_migrate_fini()` destroys and clears it.

## Dependencies
The header only forward-declares `struct intel_context`.

## Integration Points
`struct intel_gt` embeds `struct intel_migrate`, and migration callers test/use `m->context` through the APIs in `intel_migrate.h`.

## Risks
The single pointer is the service availability flag. If it is NULL, operations fail with `-ENODEV`; if stale, operations could use a destroyed engine/VM. Teardown must not race with active migration requests.

## Test/Build Signals
Build coverage comes from `intel_gt` and migration implementation. Runtime signals are initialization success and clean destruction of the pinned context.
