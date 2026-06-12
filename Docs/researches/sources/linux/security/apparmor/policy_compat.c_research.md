# Research: sources/linux/security/apparmor/policy_compat.c

## Purpose
`policy_compat.c` converts older AppArmor policy DFA permission encodings into the current `struct aa_perms` table format. It preserves compatibility with older userspace policy compilers and ABI versions while allowing the rest of the kernel code to use modern permission tables.

## Important APIs/Data Structures
- `aa_compat_map_xmatch()`, `aa_compat_map_policy()`, and `aa_compat_map_file()` are the public conversion entry points.
- `struct aa_policydb`, `struct aa_dfa`, and `struct aa_perms` are the converted objects.
- `dfa_user_*` and `dfa_other_*` macros extract old accept-table permission fields.
- `compute_fperms()`, `compute_xmatch_perms()`, and `compute_perms()` allocate and fill modern permission tables.
- `remap_dfa_accept()` rewrites DFA accept tables to index into the generated permission table.

## Control Flow
For old file DFAs, `compute_fperms()` creates two permission entries per DFA state: owner/user and other. It maps read, write, link, lock, execute mmap, change_profile, onexec, audit, quiet, and execute transition bits.

For old generic policydb DFAs, `compute_perms()` creates one entry per state and uses ABI-version-specific mappings for non-file and xbit fields. For xmatch DFAs, only user allow bits are converted. After table construction, `remap_dfa_accept()` makes accept entries point at the generated table and uses accept2 owner flags where needed.

## Dependencies
- AppArmor DFA table layout and accept table macros.
- Permission bit definitions from policy unpack and permission headers.
- ABI version helpers such as `VERSION_LE()` and `VERSION_GT()`.

## Integration Points
- Called by `policy_unpack.c` whenever serialized policy lacks an explicit permission table.
- Generated `struct aa_perms` entries are later verified by unpack code and consumed by file, mount, network, ptrace, and other mediation paths.

## Risks
- Bit mappings are historical ABI contracts; mistakes silently change enforcement for old policies.
- File permissions use a doubled table and owner flag semantics, while policydb and xmatch use different table sizes.
- Some older xbit mappings cannot force audit on all represented permissions, as noted in comments.
- Allocation failure must leave the policy load path with a clean `-ENOMEM` failure.

## Test/Build Signals
- Build coverage comes through AppArmor policy loading.
- Compatibility tests should load v5-v9 policies without explicit permission tables and compare decisions against expected old policy behavior.
- Useful checks include file owner/other behavior, execute transition indexes, xmatch permissions, lock/xbit mapping, and accept table index verification after conversion.
