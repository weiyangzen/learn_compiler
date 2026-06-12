# Research: sources/linux/tools/perf/util/bpf-filter.l

## Purpose
Defines the flex lexer for perf's BPF sample filter language. It tokenizes sample fields, operators, constants, numeric values, cgroup paths, comma separators, and logical OR.

## Important APIs/Data Structures
The lexer emits bison tokens such as `BFT_SAMPLE`, `BFT_SAMPLE_PATH`, `BFT_OP`, `BFT_NUM`, `BFT_PATH`, and `BFT_LOGICAL_OR`. Helper functions populate `perf_bpf_filter_lval` with terms, term parts, operators, numeric constants, and paths. `perf_bpf_filter_needs_path` gates whether an arbitrary path token is valid.

## Control Flow
Numeric rules parse decimal and hexadecimal values. Field-name rules map strings like `ip`, `tid`, `weight1`, `mem_op`, and `cgroup` to filter terms. Operator rules map textual comparisons and bitwise `&` to BPF filter operators. Memory and TLB symbolic constants map to perf memory data-source bit values. Any remaining non-space path-like token is accepted only after a path-taking term such as `cgroup`; otherwise it emits an error token.

## Dependencies
It depends on flex, the generated bison header, Linux perf event memory constants, `bpf-filter.h`, and the shared parser global `perf_bpf_filter_needs_path`.

## Integration Points
`perf_bpf_filter__parse()` scans user filter strings with this lexer and sends tokens to the grammar in `bpf-filter.y`. The term and constant names here define the user-facing filter language.

## Risks
Rule ordering matters: identifiers and path tokens overlap, so adding a new keyword must appear before the generic path rule. `perf_bpf_filter_lval.path` points at flex text, so parser actions must consume it before buffer destruction. Aliases such as `ins_lat` and `retire_lat` intentionally map to weight struct parts.

## Test/Build Signals
Build requires generated flex output with the `perf_bpf_filter_` prefix. Runtime tests should cover every token family, cgroup path acceptance, unexpected path rejection, decimal/hex parsing, aliases, comma-separated filters, and `||` grouping.
