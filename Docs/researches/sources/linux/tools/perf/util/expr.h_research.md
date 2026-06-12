# Research: sources/linux/tools/perf/util/expr.h

## Purpose
`expr.h` declares the public support interface for perf metric expression parsing and evaluation.

## Important APIs and Data Structures
- `struct expr_scanner_ctx` carries scanner-side settings: user-requested CPU list, runtime substitution value, system-wide mode, and test mode.
- `struct expr_parse_ctx` owns the identifier hashmap and scanner context.
- `struct expr_id_data` is opaque to callers except through accessors.
- ID set APIs are `ids__new`, `ids__free`, `ids__insert`, and `ids__union`.
- Context and evaluation APIs include `expr__ctx_new`, `expr__ctx_clear`, `expr__ctx_free`, `expr__parse`, and `expr__find_ids`.
- Identifier APIs include add/delete/get/resolve/subset helpers and value/source-count accessors.
- Special expression helpers are `expr__get_literal`, `expr__has_event`, and `expr__strcmp_cpuid_str`.

## Control Flow
Metric code creates a context, populates identifiers with values or references, then either evaluates an expression or computes the required ID set. The scanner context is populated before parse calls when runtime or CPU-list-dependent behavior is needed.

## Dependencies
The header forward-declares `struct hashmap` and `struct metric_ref`, and relies on `bool`/`double` types from included compilation contexts. Implementations come from `expr.c` and generated scanner/parser files.

## Integration Points
This is the bridge from metricgroup/stat code to the expression parser. It also provides the opaque accessor layer needed by the bison grammar without exposing `struct expr_id_data` layout.

## Risks
The header does not include `stdbool.h`, so users must already have `bool` defined. Context ownership is manual; callers must free contexts and understand that added ID strings are owned by the expression layer according to implementation comments.

## Test and Build Signals
Compile all expression users to catch include-order assumptions. Runtime tests should cover context reuse via `expr__ctx_clear`, ID set union/free behavior, and both evaluation and ID-discovery parser modes.
