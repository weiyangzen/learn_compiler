# Research: sources/llvm-project/clang/test/Driver/aix-small-local-exec-dynamic-tls.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aix-small-local-exec-dynamic-tls.c`
Purpose: checks AIX-only 64-bit TLS model tuning options `-maix-small-local-exec-tls` and `-maix-small-local-dynamic-tls`, their IR attributes, and the requirement for `-fdata-sections`. Integration role: option gating plus feature-attribute forwarding. Risks: the diagnostic regexes are broad and the checks depend on LLVM IR attribute naming staying stable.
