# Research: sources/linux/security/ipe/policy_parser.c
## Purpose
This file parses plain-text IPE policies into structured operation tables and validates default coverage.

## Important APIs/Data Structures
- `ipe_parse_policy()` is the public parser entry point.
- `ipe_free_parsed_policy()` releases parsed policy trees.
- Header tokens require `policy_name=%s policy_version=%s` in order.
- Operation, action, and property match tables define the accepted policy language.
- Rules are stored as `struct ipe_rule` with ordered property lists inside per-operation tables.

## Control Flow
The parser duplicates policy text, splits on newlines, strips comments/trailing whitespace, parses the first non-empty line as the header, and parses subsequent lines as rules. Rule parsing expects optional `DEFAULT`, then operation, then zero or more properties, with action as the final token. Defaults cannot have properties. Validation requires either a global default or a default action for every operation.

## Dependencies
The parser depends on Linux match-token parser helpers, allocation/list APIs, ctype helpers, IPE policy structures, and digest parsing for digest-valued properties.

## Integration Points
`policy.c` invokes `ipe_parse_policy()` after verifying or duplicating policy text. KUnit tests in `policy_tests.c` exercise parser success/failure cases. Evaluator and audit code consume the parsed structures.

## Risks
The language is order-sensitive; action must be last and header tokens must appear in fixed order. Unsupported property values fail at parse time only when token matching or digest parsing catches them. A policy with provider-specific properties can parse even if the runtime evaluator for that provider is compiled as always false.

## Test/Build Signals
The included KUnit suite covers basic policies, comments, whitespace, version errors, missing defaults, invalid ordering, duplicate defaults, invalid actions, unknown operations, old-style digests, and wide-string rejection. Additional tests should cover all optional provider properties when enabled.
