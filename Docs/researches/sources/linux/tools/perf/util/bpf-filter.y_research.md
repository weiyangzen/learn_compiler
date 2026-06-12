# Research: sources/linux/tools/perf/util/bpf-filter.y

## Purpose
Defines the bison grammar for perf's BPF sample filter expressions. It builds `perf_bpf_filter_expr` lists from lexer tokens.

## Important APIs/Data Structures
The parser receives `struct list_head *expr_head` as a parse parameter. Semantic values include numeric values, paths, sample term/part pairs, operators, and expression pointers. It uses `perf_bpf_filter_expr__new()` to allocate expression nodes and `perf_bpf_filter_needs_path` to coordinate cgroup path lexing.

## Control Flow
A filter is either a single term or comma-separated terms. A term can be a simple expression or an OR group built with `BFT_LOGICAL_OR`. The first OR wraps the left expression in a `PBF_OP_GROUP_BEGIN` node and appends both children to its `groups` list; additional ORs append more group members and increment the group count in `val`. Simple expressions compare a sample term with a numeric value. Path expressions are limited to cgroup terms and accept only `==` or `!=`, resolving the path to a cgroup id.

## Dependencies
It depends on bison, Linux list helpers, `bpf-filter.h`, and cgroup helpers (`cgroup__new()`, `read_cgroup_id()`, `cgroup__put()`).

## Integration Points
The grammar is invoked by `perf_bpf_filter__parse()` and produces the expression lists consumed by `bpf-filter.c` when populating BPF map entries.

## Risks
Nested OR groups are not modeled. If cgroup id lookup fails, the expression is still created with value zero, which callers must interpret carefully. Parser error reporting goes to stdout via `printf`, unlike most perf diagnostics that use `pr_err`.

## Test/Build Signals
Build requires bison output compatible with the flex prefix. Runtime tests should parse single expressions, comma-separated AND expressions, OR groups, cgroup equality/inequality, invalid cgroup operators, and syntax errors.
