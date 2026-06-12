# Research: sources/linux/scripts/Makefile.compiler

## Purpose
`Makefile.compiler` provides generic compiler, assembler, linker, and Rust flag-probing macros for the Kbuild make phase.

## Important APIs/data structures
Important helpers include `cc-cross-prefix`, `try-run`, `as-option`, `as-instr`, `__cc-option`, `cc-option`, `cc-option-yn`, `cc-disable-warning`, `gcc-min-version`, `clang-min-version`, `rustc-min-version`, `ld-option`, and Rust option helpers.

## Control flow
The macros run temporary compile/link/probe commands under `.tmp_$$`, return either supported or fallback flags, and clean temporary output through shell traps.

## Dependencies
It depends on GNU Make shell expansion, configured `CC`, `LD`, `RUSTC`, Kbuild flags, and version variables from configuration.

## Integration points
Architecture makefiles and sanitizer/debug warning fragments call these helpers to add only supported flags.

## Risks
Probes can mask toolchain wrapper issues, and Clang/GCC behavior differences require careful selection of `cc-option` versus explicit version checks.

## Test/build signals
Generated compile commands should contain supported flags and avoid unsupported alternatives; failed probes should not leave `.tmp_*` directories.
