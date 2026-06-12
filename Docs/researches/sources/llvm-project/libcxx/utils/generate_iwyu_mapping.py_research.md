# Research: sources/llvm-project/libcxx/utils/generate_iwyu_mapping.py

## Purpose
This script generates libc++ Include-What-You-Use private-to-public header mappings for `libcxx.imp`.

## Important APIs and Data Structures
`IWYU_mapping(header)` is the central policy function. It returns `None` for ignored internal headers, or a list of public headers that should replace a private include. It handles special cases such as `__config` to `version`, `__hash_table` to unordered containers, `__tree` to ordered containers, forward declaration headers, and generic `__detail/path.h` mappings. `main(argv)` parses `-o` and writes the mapping list.

## Control Flow
The script iterates over `libcxx.header_information.all_headers`, calls `IWYU_mapping()` for each header, expands multi-target mappings into `(private, public)` pairs, validates each public target against `public_headers`, then writes sorted IWYU records in the expected `{ include: [...] }` syntax.

## Dependencies
It imports `argparse`, `os`, `pathlib`, `re`, `sys`, `typing`, and `libcxx.header_information`. Its correctness depends on `header_information.py` accurately discovering all libc++ headers and public header names.

## Integration Points
The output is consumed by IWYU tooling to recommend public libc++ headers instead of implementation-detail includes. It is also tied to header layout changes because new internal directories often require new mapping rules.

## Risks
Generic regex fallbacks can map a new private header to an invalid or semantically wrong public header. Validation catches non-public targets but not incomplete multi-header mappings. Ignored directories such as `__support` and `__pstl` are policy-sensitive and may need revisiting as headers move.

## Test/Build Signals
The strongest signal is a successful generator run with no validation error. IWYU integration tests or downstream `include-what-you-use` checks should show stable mappings. Header tree changes should be followed by regenerating and reviewing `libcxx.imp` diffs.
