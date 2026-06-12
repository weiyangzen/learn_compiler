# Research: sources/linux/security/tomoyo/environ.c

## Purpose
`environ.c` implements TOMOYO's `misc env` policy, which controls environment variable names observed during exec processing. It checks names against per-domain `struct tomoyo_env_acl` entries and parses policy lines that add or remove those entries.

## Important APIs and Data Structures
- `tomoyo_env_perm()` is the exported permission check for one environment variable name. It fills `r->param.environ.name`, sets `TOMOYO_TYPE_ENV_ACL`, runs ACL lookup, and audits/supervises the result.
- `tomoyo_check_env_acl()` matches the request environment name against an ACL pattern using `tomoyo_path_matches_pattern()`.
- `tomoyo_audit_env_log()` formats violations as `misc env <name>`.
- `tomoyo_write_misc()` dispatches `misc env ` policy lines to `tomoyo_write_env()`.
- `tomoyo_write_env()` validates names, rejects names containing `=`, interns the name, and updates the current domain ACL list with duplicate detection from `tomoyo_same_env_acl()`.

## Control Flow
- Exec environment scanning in `domain.c` extracts each environment variable name before `=`, TOMOYO-encodes it, and calls `tomoyo_env_perm()`.
- `tomoyo_env_perm()` ignores NULL or empty names, fills temporary `struct tomoyo_path_info`, and loops while `tomoyo_supervisor()` asks for retry.
- Policy updates arrive through `common.c` via `tomoyo_write_domain2()` after the `misc ` prefix is stripped.
- Add/delete operations use the generic `tomoyo_update_domain()` path, so conditions may be attached to env ACLs but transition preferences are rejected by `domain.c` unless they are execute ACLs.

## Dependencies
- Depends on `common.h` for request structures, env ACL type, domain update APIs, path info filling, name interning, and supervisor logging.
- Integrates with `domain.c` exec environment scanning and `common.c` policy parsing/securityfs handlers.
- Uses TOMOYO string validation and pattern matching helpers declared in `common.h`.

## Integration Points
- The only runtime caller in this subset is `tomoyo_environ()` inside `domain.c`, after exec domain selection succeeds.
- Policy serialization for env ACLs is handled by `common.c` through `tomoyo_print_entry()`.
- GC releases env ACL interned names in `gc.c`.

## Risks
- The policy matches only variable names, not values. Value-sensitive environment decisions must use `exec.envp[]` conditions from `condition.c`, not `misc env`.
- `tomoyo_write_env()` rejects `=` in policy tokens; allowing it would mismatch the runtime name-only extraction semantics.
- Non-enforcing modes are normalized by the caller in `domain.c`; this file returns the supervisor result according to the current request mode.

## Test and Build Signals
- Policy tests should add/delete `misc env NAME`, reject `NAME=value`, reject malformed words, and verify duplicate suppression.
- Runtime exec tests should verify allowed/denied environment names in enforcing mode and logging/learning behavior in other modes.
- Build signals are simple: this file should compile with the shared TOMOYO prototypes and no standalone kernel dependencies beyond `common.h`.
