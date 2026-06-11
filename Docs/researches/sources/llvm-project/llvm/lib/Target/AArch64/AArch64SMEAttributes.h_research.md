# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SMEAttributes.h

Source group: `group-006408-da286d7e5fb3`
Grouped report: `Docs/researches/groups/group-006408-da286d7e5fb3_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SMEAttributes.h`

- **Purpose:** Declares the `SMEAttrs` and `SMECallAttrs` abstractions used to reason about SME ACLE attributes without repeated string matching.
- **Important symbols/configuration:** `StateValue` encodes `None/In/Out/InOut/Preserved/New`; `Mask` defines the manual bit layout for streaming flags, `SME_ABI_Routine`, `ZA_State_Agnostic`, and packed ZA/ZT0 state fields. Query helpers expose higher-level predicates like `hasPrivateZAInterface`, `sharesZT0`, `requiresLazySave`, and `requiresPreservingAllZAState`.
- **Dependencies/configuration:** Includes `llvm/IR/Function.h` and forward-declares `CallBase`, `AttributeList`, and `RTLIB::RuntimeLibcallsInfo`. The bitfield layout is entirely manual, with `ZA_Shift/ZA_Mask` and `ZT0_Shift/ZT0_Mask`.
- **Integration role:** This header is the type-safe policy layer between raw IR attributes/runtime-libcall metadata and backend decisions about streaming-mode transitions and ZA/ZT0 preservation.
- **Risks/quirks:** Because the encoding is manual, any new SME attribute must update both bit assignments and query/validation logic consistently. `callee()` is context-sensitive for indirect calls: it returns callsite attrs instead of declaration attrs.
- **Study notes:** Start with `SMEAttrs`’ query methods to understand the vocabulary, then read `SMECallAttrs`’ policy helpers. The distinction between shared/private/agnostic ZA interfaces is the central concept that later codegen decisions build on.
