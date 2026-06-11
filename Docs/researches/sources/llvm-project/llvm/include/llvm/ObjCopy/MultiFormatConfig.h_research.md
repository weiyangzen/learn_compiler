# Research: sources/llvm-project/llvm/include/llvm/ObjCopy/MultiFormatConfig.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/ObjCopy/MultiFormatConfig.h`
Purpose: abstract interface for configuration objects that can expose common plus per-format settings. Important symbols: pure virtual getters for `CommonConfig` and every supported format config, returning `Expected` for format-specific access. Dependencies: `Error.h`. Integration role: decouples generic objcopy dispatch from any concrete CLI/config storage type. Risks/study notes: every caller must be prepared for per-format getter failure, which is the mechanism for reporting unsupported options.
