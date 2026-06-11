# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-xt-c910v2.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-xt-c910v2.c`
Purpose: checks a T-Head `rv64` CPU profile with many vendor `xthead*` extensions but no vector umbrella `v`. Important symbols are scalar/cache/bitmanip baselines plus `xtheadba/bb/bs/cmo/condmov/fmemidx/mac/memidx/mempair/sync`, along with supervisor-memory extensions. Integration role: regression coverage for vendor-specific extension naming and ordering in printed output. Risk/study note: the vendor extension cluster is the key ABI/tooling-relevant part.
