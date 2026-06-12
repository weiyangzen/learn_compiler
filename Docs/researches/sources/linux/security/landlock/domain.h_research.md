# Research: sources/linux/security/landlock/domain.h

## Purpose
Defines Landlock domain hierarchy and audit metadata structures, plus hierarchy refcount helpers used by immutable ruleset domains.

## Important APIs and Data Structures
- `enum landlock_log_status` tracks pending, recorded, or disabled audit logging.
- `struct landlock_details` stores domain creator PID, UID, command, and executable path.
- `struct landlock_hierarchy` links parent domains and stores refcount; audit builds add log status, denial count, ID, details, and logging flags.
- `landlock_get_hierarchy()` and `landlock_put_hierarchy()` manage hierarchy lifetime.

## Control Flow
Each merged domain gets a hierarchy node. Parent links are held by incrementing parent usage. Releasing walks upward while refcounts drop to zero, logging domain deallocation, freeing audit details, then freeing nodes.

## Dependencies
Depends on path, PID, scheduler, refcount, audit, and access definitions. Audit-off builds provide no-op initialization and detail-free helpers.

## Integration Points
`ruleset.c` allocates and links hierarchy nodes. `audit.c` traverses them to attribute denials to layers. Task and filesystem scope checks compare hierarchy ancestry.

## Risks
Hierarchy lifetime is shared across rulesets and audit logging; refcount mistakes can break scope comparisons or produce use-after-free. `LANDLOCK_PATH_MAX_SIZE` includes room for `" (deleted)"`, and the static allocation bound must remain true.

## Test/Build Signals
Audit-enabled builds exercise hierarchy logging through `domain.c` and `audit.c` KUnit. Runtime signal is balanced `allocated` and `deallocated` domain audit records for logged domains.
