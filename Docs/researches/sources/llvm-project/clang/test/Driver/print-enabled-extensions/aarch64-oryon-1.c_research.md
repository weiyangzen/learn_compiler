# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-oryon-1.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-oryon-1.c`
Purpose: checks the extension printout for `-mcpu=oryon-1`. The expected set is modern but narrower than `olympus`: it includes `AMUv1p1`, `BTI`, `ECV`, `FGT`, `FlagM2`, `SB`, `SPECRES`, and crypto features, but notably no SVE/SVE2 lines in the visible output. Integration role: captures Qualcomm-style CPU preset behavior in the shared driver printer. Risk/study note: useful for studying absence as much as presence, since missing SVE-like lines are part of the contract.
