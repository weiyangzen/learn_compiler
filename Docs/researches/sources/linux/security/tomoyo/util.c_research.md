# Research: sources/linux/security/tomoyo/util.c

## Purpose
Provides TOMOYO shared utility logic for policy parsing, token validation, path metadata, wildcard matching, request initialization, mode lookup, executable discovery, and learning-mode quota checks.

## Important APIs/Data Structures
Important exported helpers include `tomoyo_read_token()`, `tomoyo_parse_ulong()`, `tomoyo_parse_name_union()`, `tomoyo_parse_number_union()`, `tomoyo_normalize_line()`, `tomoyo_correct_*()`, `tomoyo_find_domain()`, `tomoyo_fill_path_info()`, `tomoyo_path_matches_pattern()`, `tomoyo_get_exe()`, `tomoyo_get_mode()`, `tomoyo_init_request_info()`, and `tomoyo_domain_quota_is_ok()`.

## Control Flow
Policy text is normalized and tokenized, scalar/name unions resolve either literal values or groups, and validation enforces TOMOYO escape/pattern syntax. Path info stores constant-prefix and pattern flags, then matching compares literal prefixes before recursive wildcard matching. Request initialization resolves domain/profile mode, and learning quota walks active ACLs to count permission bits.

## Dependencies
Uses TOMOYO policy lists, SRCU read-side locking, kernel hash/time/string helpers, `get_mm_exe_file()`, path realpath conversion, group/name interners, profile/config data, and RCU list traversal.

## Integration Points
Used by nearly every TOMOYO parser and enforcement file, including network ACL parsing, securityfs domain transition, domain lookup, audit path formatting, profile mode selection, and learning-mode policy generation.

## Risks
Wildcard grammar is compact and recursion-limited; subtle validation changes can broaden or narrow policy matches. Quota counting tolerates races with ACL merges, and mode lookup disables checks until policy is loaded, which is security-relevant during boot.

## Test/Build Signals
Build signal is TOMOYO utility compilation. Good tests include parsing numeric bases/ranges/groups, validating invalid escape forms, matching wildcard/subtraction/recursive path patterns, and checking learning-mode quota warnings.
