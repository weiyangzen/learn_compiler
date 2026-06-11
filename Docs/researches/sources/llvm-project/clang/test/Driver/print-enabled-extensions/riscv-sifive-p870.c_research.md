# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-sifive-p870.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-sifive-p870.c`
Purpose: validates a large SiFive `rv64` CPU profile with scalar, vector, crypto, BF16, cache-block, privilege, and pointer-masking extensions. Important symbols include `b`, `v`, `zicbo*`, `zicc*`, `zfa/zfh`, `zkr/zkt`, many `zvk*` vector-crypto rows, `zvl*`, and `supm`, all echoed into a long ISA string. Integration role: high-coverage regression for advanced RISC-V CPU modeling. Risk/study note: this file is especially sensitive to implied-extension rules and ISA-string canonical ordering.
