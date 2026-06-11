# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-grace.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-grace.c`
Purpose: combined CPU and native-detection test for `-mcpu=grace`, plus `-mcpu=native` and `-march=native` under an `LLVM_CPUINFO` fixture. Important dependencies are stronger here: `REQUIRES: aarch64-registered-target,aarch64-host,system-linux`, the external cpuinfo input, and extra `-###` checks proving native detection lowers to `-target-cpu neoverse-v2`; the printed features form a broad server profile with SVE2, SVE crypto, MTE, `SPE`, and modern control/security extensions. Integration role: ties feature printing to host CPU detection logic, not just static tables. Risk/study: this is one of the highest-integration tests in the set because it exercises host/native plumbing and driver lowering.
