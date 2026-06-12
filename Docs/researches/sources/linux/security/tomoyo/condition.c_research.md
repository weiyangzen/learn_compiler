# Research: sources/linux/security/tomoyo/condition.c

## Purpose
`condition.c` parses, interns, prints indirectly through `common.c`, and evaluates optional condition clauses attached to TOMOYO ACL entries. Conditions can compare task IDs, credentials, exec argument counts, path inode attributes, file modes, symlink targets, exec realpaths, numeric ranges, name patterns, `exec.argv[]`, `exec.envp[]`, grant-log preferences, and domain transition preferences.

## Important APIs and Data Structures
- `LIST_HEAD(tomoyo_condition_list)` stores shared `struct tomoyo_condition` objects with reference counts.
- `tomoyo_get_condition()` parses the remaining condition text in `struct tomoyo_acl_param`, performs a dry run to count elements, allocates a packed condition object, parses again into its tail arrays, and commits/deduplicates it.
- `tomoyo_condition()` evaluates a condition against `struct tomoyo_request_info`, using request object metadata, exec metadata, current task credentials, and parsed operands.
- `tomoyo_get_attributes()` lazily populates `struct tomoyo_obj_info` with mini stat information for path1, path2, and their parent dentries.
- `tomoyo_del_condition()` is implemented in `gc.c` but called here during duplicate cleanup and parse failure.
- Internal helpers include `tomoyo_scan_bprm()`, `tomoyo_argv()`, `tomoyo_envp()`, `tomoyo_scan_exec_realpath()`, `tomoyo_parse_argv()`, `tomoyo_parse_envp()`, `tomoyo_parse_name_union_quoted()`, and `tomoyo_commit_condition()`.

## Control Flow
- When a domain-policy writer sees trailing condition text, `tomoyo_update_domain()` calls `tomoyo_get_condition()`.
- `tomoyo_get_condition()` first extracts an optional transition preference (`keep`, `child`, `parent`, `reset`, `initialize`, domain name, or path-like token) and then parses repeated `left=value` or `left!=value` clauses.
- The parser uses a two-pass strategy: count conditions, numbers, names, argv clauses, and envp clauses; allocate one packed object; restore overwritten delimiters; then fill arrays in deterministic order.
- `tomoyo_commit_condition()` looks for a byte-identical existing condition, increments its users count if found, otherwise adds the new condition to `tomoyo_condition_list` after quota checking.
- `tomoyo_condition()` walks condition elements, resolves operands to ranges or strings, handles bit tests for permission flags, compares ranges, then scans exec argv/envp only after numeric/string tests have passed.
- `tomoyo_scan_bprm()` reads argv/envp from `linux_binprm` pages through `tomoyo_dump_page()`, TOMOYO-encodes values, and checks that every positive condition was observed and every negative condition remains valid.

## Dependencies
- Depends on `common.h` for condition indexes, request/object/exec structures, name and number unions, group matching, path pattern matching, task helpers, and reference helpers.
- Calls `tomoyo_parse_number_union()`, `tomoyo_parse_name_union()`, `tomoyo_get_domainname()`, `tomoyo_get_name()`, `tomoyo_realpath_from_path()`, `tomoyo_compare_name_union()`, `tomoyo_number_matches_group()`, and `tomoyo_dump_page()`.
- Uses kernel page, credential, inode, dentry, user namespace, and MM helpers indirectly through the included TOMOYO and Linux headers.

## Integration Points
- `domain.c` attaches conditions to ACL entries through `tomoyo_update_domain()` and later asks `tomoyo_condition()` during `tomoyo_check_acl()`.
- `file.c`, `mount.c`, and `environ.c` provide `struct tomoyo_request_info` and `struct tomoyo_obj_info` fields that condition evaluation may inspect.
- Exec domain transition in `domain.c` depends on `cond->transit` set by this file for `file execute` ACLs.
- GC must understand the packed tail arrays to release names, number groups, argv values, and envp names/values.

## Risks
- The parser mutates the input line while parsing and later restores delimiters. Incorrect restore logic can corrupt policy text for subsequent parsing.
- Packed condition layout relies on exact counts and pointer arithmetic; off-by-one count bugs become memory corruption.
- `tomoyo_scan_bprm()` truncates long arguments at `TOMOYO_EXEC_TMPSIZE - 10`, so very long argv/envp values are intentionally compared in encoded/truncated form.
- Attribute conditions are request-type-sensitive. A condition referencing path2 or symlink target will fail if the request did not populate that object field.
- Bit-operation comparisons are valid only with permission operands; the evaluator rejects nonsensical bit-to-bit cases.

## Test and Build Signals
- Parser tests should cover equality, inequality, numeric ranges, groups, quoted names, argv/envp clauses, `NULL` envp values, grant-log preferences, and transition preferences.
- Runtime tests should exercise conditions on open, symlink, rename/link, mkdev, mount, and exec requests to verify object and exec metadata population.
- Build/static signals should include no warnings around packed condition pointer arithmetic and no missing symbol issues for `tomoyo_condition_keyword` indexes.
