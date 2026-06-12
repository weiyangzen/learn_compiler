# Research: sources/linux/security/landlock/audit.c

## Purpose
Creates Landlock audit records for denied access requests and domain lifetime events. It maps denied access bits to stable textual blocker names and attributes denials to the youngest responsible domain layer.

## Important APIs and Data Structures
- `fs_access_strings[]` and `net_access_strings[]` map UAPI rights to audit labels.
- `landlock_log_denial()` emits `AUDIT_LANDLOCK_ACCESS`.
- `landlock_log_drop_domain()` emits domain deallocation records.
- Helpers `get_hierarchy()`, `get_denied_layer()`, and `get_layer_from_deny_masks()` identify the domain layer to log.
- `struct landlock_request` from `audit.h` carries audit payload, request type, access bits, and layer/deny masks.

## Control Flow
On denial, the caller supplies a subject and request. The function validates request shape, derives the missing access bits and youngest denying layer, skips disabled domains, increments denial counters, checks audit enablement and per-domain same-exec/new-exec logging flags, emits access audit data, and logs the domain allocation record the first time the domain appears. Domain drop logging only runs for domains previously recorded.

## Dependencies
Depends on Linux audit and LSM audit APIs, Landlock credential/domain/ruleset types, ID allocation, and access-mask helpers.

## Integration Points
Called by `fs.c`, `net.c`, task code outside this list, and hierarchy cleanup in `domain.h`. Domain details are initialized by `domain.c`; IDs come from `id.c`.

## Risks
Request validation is strict: callers must set either `layer_plus_one` or `access`, and must provide matching layer-mask or deny-mask context. Logging is intentionally best effort and can race, so duplicate domain allocation logs are accepted. Incorrect access-bit string tables would mislead audit consumers.

## Test/Build Signals
Compiled only with `CONFIG_AUDIT`. KUnit tests cover hierarchy lookup, denied-layer selection, and deny-mask layer extraction. Runtime signals are `AUDIT_LANDLOCK_ACCESS` and `AUDIT_LANDLOCK_DOMAIN` records.
