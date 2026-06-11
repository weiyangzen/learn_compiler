# Research: sources/llvm-project/clang/test/Driver/aarch64-mcpu-native.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-mcpu-native.c`
Purpose: tests host CPU detection for `-mcpu=native`/`-march=native` using injected `LLVM_CPUINFO` fixtures, plus `--print-enabled-extensions` output formatting. Important symbols are fake host profiles like `neoverse-n1`, `cortex-a57`, `cortex-a72`, and `cortex-a76`. Risk/study: combines host-detection, extension-reporting UX, and driver CPU selection.
