# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-sifive-x160.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-sifive-x160.c`
Purpose: checks `sifive-x160` with `-menable-experimental-extensions`, so it covers both stable and experimental extension printing. Important rows are compressed-code-size extensions (`zce`, `zcmp`, `zcmt`), vector/BF16 pieces, vendor `xsfcease`, and experimental `zicfilp`, `zvdot4a8i`, `zvfbfa`; the ISA string must include those experimental names. Integration role: ensures experimental gating and serialization work together. Risk/study note: this is brittle to experimental version bumps.
