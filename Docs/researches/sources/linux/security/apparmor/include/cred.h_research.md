# Research: sources/linux/security/apparmor/include/cred.h

## Purpose
This header defines inline helpers for attaching, retrieving, refreshing, and temporarily holding AppArmor labels stored in Linux credential security blobs. It is the main bridge between task credentials and AppArmor's label model.

## Important APIs/data structures
`cred_label()` and `set_cred_label()` read and write the `struct aa_label *` stored at `apparmor_blob_sizes.lbs_cred`. `aa_get_newest_cred_label()` resolves stale labels through the label replacement proxy. Conditional-reference helpers such as `aa_get_newest_cred_label_condref()` and `aa_put_label_condref()` avoid unnecessary refcount operations when a credential already points at a fresh label. Critical-section helpers provide current-label access patterns for lock-safe and sleeping contexts.

## Control flow
The fast path reads the label directly from `current_cred()` or a supplied credential. If `label_is_stale()` is true, helpers obtain the newest replacement label and mark that a put is required. `begin_current_label_crit_section()` may sleep, refreshes stale current credentials through `aa_replace_current_label()`, and returns a label that must be paired with `end_current_label_crit_section()`.

## Dependencies
It depends on Linux credentials, scheduler, slab allocation, and AppArmor `label.h`, `policy_ns.h`, and `task.h`. The helpers require the LSM blob offsets exported by `lsm.c`.

## Integration points
`lsm.c` uses these helpers throughout hook implementations to fetch current, target, file, and socket labels. Policy replacement in `label.c` makes the stale-label refresh path meaningful. Namespace lookup flows use `aa_get_current_ns()` from the current label's namespace.

## Risks
Critical-section helpers are only valid while the task credential cannot change; using them across credential replacement can leave a stale or unreferenced label. Lock-safe variants do not update task credentials, so long-lived callers must not assume they refreshed the credential blob. Missing put calls on conditional references leak labels.

## Test/build signals
Build signals are successful compilation of credential hooks and current-label users. Runtime signals include correct label preservation across `prepare_creds`, correct stale-label refresh after policy replacement, and no refcount leaks when current-label critical sections are exercised by path, socket, signal, and resource hooks.
