# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCShuffler.cpp

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCShuffler.cpp`
- Purpose: MC-facing wrapper around `HexagonShuffler` that copies bundle contents into the shuffler, preserves extenders, and writes shuffled packets back.
- Important symbols: `DisableShuffle` CLI flag; `HexagonMCShuffler::init/copyTo/reshuffleTo`; three `HexagonMCShuffle` overloads for normal shuffle, duplex-attempt shuffle, and incremental insertion with fixup-count constraints.
- Dependencies/integration: consumes `HexagonMCInstrInfo::bundleInstructions/getUnits/hasDuplex/hasImmExt/replaceDuplex`; delegates legality and ordering to `HexagonShuffler`.
- Risks/study notes: duplex path mutates a temporary packet and retries candidates greedily; incremental insertion path contains explicit workaround comments for duplex slot accounting, which signals known model limitations.
