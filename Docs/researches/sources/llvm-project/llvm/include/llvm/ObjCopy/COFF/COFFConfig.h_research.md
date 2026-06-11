# Research: sources/llvm-project/llvm/include/llvm/ObjCopy/COFF/COFFConfig.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/ObjCopy/COFF/COFFConfig.h`
Purpose: COFF-specific configuration payload for objcopy/strip operations. Important symbols: optional subsystem and subsystem-version overrides. Dependencies: only `<optional>`. Integration role: returned through `MultiFormatConfig` when dispatching to COFF-specific objcopy logic. Risks/study notes: this is intentionally narrow; unsupported COFF transformations must live in `CommonConfig` or implementation code elsewhere.
