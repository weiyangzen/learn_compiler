# Research: sources/llvm-project/llvm/include/llvm/Remarks/HotnessThresholdParser.h

Source group: `group-006229-45868fe3e6c1`
Grouped report: `Docs/researches/groups/group-006229-45868fe3e6c1_research.md`

## `sources/llvm-project/llvm/include/llvm/Remarks/HotnessThresholdParser.h`
Implements a tiny parser for `*-remarks-hotness-threshold` options with either integer input or the special `auto` token. Key items are `parseHotnessThresholdOption` and `HotnessThresholdParser`, which returns `std::optional<uint64_t>` and uses `std::nullopt` to defer threshold selection to profile-summary-based logic later. Dependencies are command-line support and `Error`; integration role is CLI normalization before optimization-remark filtering. Risk/study note: negative integers are coerced to `0` rather than rejected, so “disable threshold” semantics are encoded by value rather than absence.
