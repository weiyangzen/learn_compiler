# Research: sources/linux/security/apparmor/include/policy_compat.h

## Purpose
This header declares compatibility mapping for older AppArmor policy ABI versions. It allows serialized policy generated for earlier ABI levels to be translated into current internal permission and policydb layouts.

## Important APIs/data structures
ABI helpers mask version bits with `K_ABI_MASK` and compare versions using `VERSION_LT`, `VERSION_LE`, and `VERSION_GT`. Version constants `v5` through `v9` document milestones such as base policy, per-entry mediation checks, full network masking, and xbits-as-permission-bits. `FORCE_COMPLAIN_FLAG` carries a compatibility mode flag.

## Control flow
Policy unpacking can call `aa_compat_map_xmatch()`, `aa_compat_map_policy()`, and `aa_compat_map_file()` after reading old-format policydbs. These functions rewrite tables or permission encodings before runtime mediation uses them.

## Dependencies
It includes `policy.h` for `struct aa_policydb` and the permission/policy data structures being remapped.

## Integration points
Policy loading and unpacking code use this compatibility layer before profiles become active. Network and file mediation depend indirectly on the mappings because they consume the normalized policydb tables.

## Risks
Compatibility code is security-sensitive because mistakes can reinterpret old allow/deny bits. Version comparisons must mask non-version flags correctly. Adding a new ABI version requires updating both parser expectations and compatibility transforms.

## Test/build signals
Runtime signals include successful loading of supported old policy ABI versions and identical decisions after mapping compared with native current policy. Build signals include unpack/compat code compiling against current `aa_policydb`.
