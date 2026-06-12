# Research: sources/linux/security/apparmor/policy_unpack.c

## Purpose
`policy_unpack.c` parses AppArmor's serialized binary policy format from userspace into kernel profiles, rulesets, DFAs, permission tables, tags, rlimits, secmarks, xattrs, transition tables, and raw policy metadata. It validates the parsed data before policy replacement uses it.

## Important APIs/Data Structures
- `struct aa_ext` tracks the serialized buffer start, end, current position, and ABI version.
- `aa_loaddata_alloc()`, `__aa_loaddata_update()`, `aa_rawdata_eq()`, `aa_loaddata_kref()`, and `aa_ploaddata_kref()` manage raw loaded policy data and exported rawdata lifetime.
- KUnit-visible primitive unpackers include `aa_inbounds()`, `aa_unpack_u16_chunk()`, `aa_unpack_X()`, `aa_unpack_nameX()`, `aa_unpack_u32()`, `aa_unpack_u64()`, `aa_unpack_array()`, `aa_unpack_blob()`, `aa_unpack_str()`, and `aa_unpack_strdup()`.
- `unpack_pdb()`, `unpack_profile()`, `verify_header()`, `verify_profile()`, and `aa_unpack()` are the main parse and validation stages.
- `aa_load_ent_alloc()` and `aa_load_ent_free()` wrap unpacked profiles for atomic policy loading.

## Control Flow
`aa_unpack()` initializes an `aa_ext` over the raw load data and loops until the buffer is consumed. Each profile begins with `verify_header()`, then `unpack_profile()` parses the profile struct, optional namespace, rename and attach data, xmatch policydb, flags, capabilities, xattrs, rlimits, secmarks, generic policydb, file policydb, and arbitrary key/value data.

`unpack_pdb()` parses optional tags, explicit permission tables, a DFA blob, start states, class start indexes, optional transition tables, and compatibility cases. If a policy lacks explicit permission tables, `policy_compat.c` conversion is invoked by the caller. After parsing, `verify_profile()` checks DFA accept indexes and permission table consistency.

When configured, the load data is hashed and optionally compressed for raw binary export. On any failure, the function audits the precise unpack offset and frees all profiles already staged on the load list.

## Dependencies
- AppArmor policy, match/DFA, crypto, file, path, signal, audit, and compatibility helpers.
- Kernel unaligned access helpers, ctype validation, rhashtable, and optional zstd compression.
- KUnit visibility/export macros for primitive unpacker tests.

## Integration Points
- `policy.c` calls `aa_unpack()` before profile replacement.
- `policy_unpack_test.c` directly tests the KUnit-visible primitive unpackers.
- AppArmor filesystem rawdata export uses loaddata dents, revision updates, and optional zstd compression.
- Compatibility conversion feeds old userspace policy formats into the modern enforcement paths.

## Risks
- The serialized format is an ABI; parser ordering and optional-field handling must stay compatible across versions v5 through v9.
- Bounds handling must reset `e->pos` on failed optional parses to avoid desynchronizing the stream.
- Permission verification protects against invalid indexes into transition and tag tables.
- Compression and rawdata export add lifetime paths that must avoid sleeping while holding unsafe references.
- Partial profile loads must free staged profiles and namespace strings on every error path.

## Test/Build Signals
- KUnit coverage exists in `policy_unpack_test.c` for primitive unpack helpers and bounds failures.
- Build variants should include AppArmor with KUnit visibility, policy hashing, raw binary export, and zstd export compression.
- Runtime audit records with `offset=` identify parser failures.
- Higher-level tests should load valid and invalid policies, old-format policies needing compatibility mapping, policies with tags/rlimits/secmarks/data, and multi-profile atomic loads.
