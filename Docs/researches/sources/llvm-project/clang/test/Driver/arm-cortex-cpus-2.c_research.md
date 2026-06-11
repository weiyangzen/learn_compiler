# Research: sources/llvm-project/clang/test/Driver/arm-cortex-cpus-2.c

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/arm-cortex-cpus-2.c`
Purpose: continuation of ARM CPU/arch mapping tests, focused on feature modifiers (`fp16`, `fp16fml`, `bf16`, `ras`), v8-M baselines, bogus input diagnostics, CPU-to-architecture defaults, mixed-case parsing, and newer Cortex/Neoverse names. Important knobs are `-mcpu=...+feature`, `-march=...+feature`, `-mfpu=crypto-neon-fp-armv8`, and endianness/Thumb variants; risks/study: several checks rely on feature ordering and some patterns look typo-prone or truncated, so edits in feature emission order can cause noisy failures.
