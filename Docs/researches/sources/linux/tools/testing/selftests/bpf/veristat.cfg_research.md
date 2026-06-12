# Research: sources/linux/tools/testing/selftests/bpf/veristat.cfg

## Purpose
This configuration file is a curated list of complex BPF selftest object-name globs for `veristat`. It narrows verifier-performance monitoring to programs that are historically useful for scale, complexity, or regression detection.

## Important APIs/data structures
- Contains plain glob patterns such as `bpf_flow*`, `bpf_loop_bench*`, `pyperf*`, `strobemeta*`, `test_verif_scale*`, `xdp_synproxy*`, and `verifier_search_pruning*`.
- Comment lines start with `#`, matching `veristat` filter-file parsing.
- Each non-comment line is consumed as an allow filter by `veristat` when passed with `-f @veristat.cfg`.

## Control flow
There is no executable control flow. `veristat` reads the file line by line, skips comments and empty lines, and appends each pattern as a filename/program-name filter. Matching object files are processed while nonmatching objects are skipped.

## Dependencies
The file depends on `veristat.c` filter-file semantics and on BPF selftest object names staying close to these patterns.

## Integration points
It is an input to BPF verifier performance workflows, especially CI or local comparison runs that should avoid processing every object in the selftest tree.

## Risks
- Renamed BPF object files can drop out of coverage silently.
- Newly complex verifier stress tests are not monitored until added.
- Patterns are broad, so unrelated future objects with matching prefixes may be included.

## Test/build signals
There is no build step. Runtime signal is `veristat -f @veristat.cfg ...` processing the intended object subset and reporting skipped files for nonmatching inputs.
