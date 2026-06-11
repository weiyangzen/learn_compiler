# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-sifive-x180.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-sifive-x180.c`
Purpose: validates a larger 64-bit SiFive profile with experimental extensions enabled. Important stable additions over `x160` include `d`, `v`, `zic64b`, `za64rs`, more `zve64*`, plus vendor FP exponential/cache-flush extensions (`xsfvf*`, `xsifivecflushdlone`); experimental rows remain `zicfilp`, `zvdot4a8i`, `zvfbfa`. Integration role: exercises mixed stable/experimental/vendor output for a high-end SiFive CPU. Risk/study note: this file strongly depends on consistent version rendering for vendor extensions.
