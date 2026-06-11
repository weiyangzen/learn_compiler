# Research: sources/llvm-project/clang/test/CodeGen/inline-asm-intel.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/inline-asm-intel.c`
Purpose: checks that Intel-syntax inline asm is accepted and emitted in either ATT or Intel output form, including MS-compat mode. Key coverage is function `f`, which references intrinsic headers and mixes raw Intel asm, explicit `.att_syntax`, and style-reset behavior. Dependencies include x86 registered target support, `-inline-asm=intel`, `-mllvm -x86-asm-syntax=...`, feature flags (`+hreset`, `+pconfig`, `+sgx`), and system intrinsic headers. Integration role: couples parser acceptance, printer style selection, and header-provided inline asm compatibility. Risk: state leakage across asm statements is intentionally tested; Clang scopes `.att_syntax` per statement unlike GCC.
