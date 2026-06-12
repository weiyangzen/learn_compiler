# Research: sources/linux/security/tomoyo/group.c

## Purpose
`group.c` implements TOMOYO path, number, and address group policy. Groups allow ACL entries and conditions to reference reusable sets through `@group` syntax instead of repeating individual path patterns, numeric ranges, or IP ranges.

## Important APIs and Data Structures
- `tomoyo_write_group()` parses and updates `path_group`, `number_group`, and `address_group` member lists.
- Duplicate checks include `tomoyo_same_path_group()`, `tomoyo_same_number_group()`, and `tomoyo_same_address_group()`.
- Match APIs include `tomoyo_path_matches_group()`, `tomoyo_number_matches_group()`, and `tomoyo_address_matches_group()`.
- Group containers are `struct tomoyo_group`; members are `struct tomoyo_path_group`, `struct tomoyo_number_group`, and `struct tomoyo_address_group`.

## Control Flow
- Exception-policy parsing in `common.c` identifies group directives and calls `tomoyo_write_group()` with the group type.
- `tomoyo_write_group()` first obtains or creates the named group with `tomoyo_get_group()`, points `param->list` at the group's member list, parses the member according to group type, and updates the member list through `tomoyo_update_policy()`.
- Path group members store interned path patterns. Number and address group members parse direct ranges only; nested `@group` references are rejected for those member types.
- Runtime matchers iterate the member list under SRCU, skip deleted entries, and return the first matching path member or a boolean for number/address overlap.

## Dependencies
- Depends on `common.h` for group structures, parsing helpers, update helpers, SRCU lock state, path pattern matching, IP comparison, and reference helpers.
- Uses `tomoyo_get_group()` from `memory.c` to share or allocate group headers.
- Used by `file.c`, `condition.c`, mount/file ACL matching, and network ACL code through name, number, and address union matching.

## Integration Points
- `tomoyo_parse_name_union()`, `tomoyo_parse_number_union()`, and IP parsing can bind policy fields to groups; the runtime comparison functions here implement those group references.
- `common.c` serializes group policy and ACL-group entries for exception policy reads.
- `gc.c` releases group member references and frees empty, unreferenced groups.

## Risks
- Path group matching returns the matched member pointer, which execute transitions can later use as a wildcarded matched path. This makes path group contents relevant to domain naming.
- Number matching uses overlap semantics for ranges, not exact equality. Policy authors and tests must account for partial overlap.
- Address matching uses bytewise range comparisons on network-order storage; IPv4/IPv6 size and ordering must be correct.
- Nested number/address groups are rejected; allowing them would require cycle handling and different GC/refcount behavior.

## Test and Build Signals
- Policy tests should add/delete path, number, and address group members; verify duplicate suppression; and reject malformed or nested number/address groups.
- Runtime tests should verify group-backed file ACLs, number ACLs, conditions, and address ACLs match expected members and ignore deleted members.
- Build signals include successful references from parsers and matchers to `tomoyo_same_ipaddr_union()` and group structures from `common.h`.
