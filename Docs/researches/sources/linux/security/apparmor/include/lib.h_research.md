# Research: sources/linux/security/apparmor/include/lib.h

## Purpose
This header collects shared AppArmor utility declarations and common structures: debug controls, assertion/logging macros, scoped namespace helpers, counted strings, generic policy list data, string tables, and security blob offsets.

## Important APIs/data structures
Debug constants and `AA_DEBUG*`, `AA_WARN`, `AA_BUG`, and `AA_ERROR` macros provide diagnostics. `struct aa_common_ref` tags kref-managed objects visible in apparmorfs. `struct aa_str_table` and `struct aa_str_table_ent` represent packed string tables. `struct counted_str` backs refcounted strings exposed through `aa_get_str()` and `aa_put_str()`. `struct aa_policy` is the common base for namespaces and profiles, with name, hierarchical name, list node, and child profile list.

## Control flow
Utility flow includes parsing and printing debug parameters, splitting fully qualified names, logging status messages, resizing/destroying string tables, allocating refcounted strings, and finding policy entries on RCU-protected lists. Inline helpers handle DFA null transitions, path mediation filtering for non-user superblocks, and namespace scope/view checks.

## Dependencies
It includes Linux slab, fs, and LSM hook definitions plus AppArmor `match.h`. It references global settings such as `aa_g_debug`, `apparmor_initialized`, and `apparmor_blob_sizes` defined elsewhere.

## Integration points
`lib.c` implements most declared utilities and global permission constants. `policy.h` embeds `struct aa_policy`. `label.h`, `cred.h`, `file.h`, `net.h`, and `lsm.c` use blob offsets, counted strings, debug macros, and namespace scope helpers.

## Risks
`AA_BUG` compiles to runtime warnings only in debug-assert builds, so invariants must not rely on side effects. Counted strings require callers to use `aa_get_str()`/`aa_put_str()` rather than raw `kfree`. Policy list lookup assumes RCU read locking.

## Test/build signals
Build signals include both debug-assert and normal configurations. Runtime signals include correct debug parameter parsing, clean string-table teardown under policy unload, and stable hierarchical policy names from `aa_policy_init()`/`aa_policy_destroy()`.
