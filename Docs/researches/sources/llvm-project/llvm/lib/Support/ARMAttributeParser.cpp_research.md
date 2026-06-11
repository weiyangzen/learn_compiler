# Research: sources/llvm-project/llvm/lib/Support/ARMAttributeParser.cpp

Source group: `group-006380-356297037217`
Grouped report: `Docs/researches/groups/group-006380-356297037217_research.md`

## `sources/llvm-project/llvm/lib/Support/ARMAttributeParser.cpp`
- Purpose: decodes and pretty-prints ARM ELF build attributes by mapping attribute tags to handler methods.
- Important symbols: `displayRoutines[]` is the central dispatch table from `ARMBuildAttrs::AttrType` to member handlers. Most handlers use `parseStringAttribute` with static lookup tables; notable custom parsers are `stringAttribute`, `CPU_arch_profile`, `ABI_align_needed`, `ABI_align_preserved`, `compatibility`, `nodefaults`, and `also_compatible_with`.
- Dependencies/configuration: depends on `ARMAttributeParser.h`, `ARMBuildAttributes.h`, `ScopedPrinter`, `StringExtras`, and generic LLVM `Error`/`Errc` machinery. It uses a decoder state (`de`, `cursor`) and optional structured printer (`sw`) supplied by the surrounding parser class.
- Integration role: support-layer decoding for ARM `.ARM.attributes` metadata, turning raw ULEB128/C-string payloads into human-readable descriptions and structured printer output.
- Risks: correctness depends on staying aligned with the ARM attribute spec and `tagToStringMap`. `also_compatible_with` is the trickiest path because it reparses nested payloads, validates inner tags, forbids recursion, prints escaped raw bytes, and manually restores cursor position.
- Study notes: start with `displayRoutines[]` to see coverage, then compare the common `parseStringAttribute` handlers against the few bespoke ones to understand where raw encoding differs.
