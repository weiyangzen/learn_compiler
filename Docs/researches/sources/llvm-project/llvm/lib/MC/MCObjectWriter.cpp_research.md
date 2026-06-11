# Research: sources/llvm-project/llvm/lib/MC/MCObjectWriter.cpp

Source group: `group-006358-6b64de7a9c8e`
Grouped report: `Docs/researches/groups/group-006358-6b64de7a9c8e_research.md`

## `sources/llvm-project/llvm/lib/MC/MCObjectWriter.cpp`
Purpose: base implementation for object writers and target writers. It holds common per-output-file bookkeeping and defines default symbol-difference resolution behavior used during relocation/layout decisions.

Important symbols/configuration:
- `MCObjectWriter::reset` clears `FileNames`, addrsig symbol tracking, `EmitAddrsigSection`, `SubsectionsViaSymbols`, and `CGProfile`.
- `recordRelocation(...)` is a no-op default hook; target writers are expected to override as needed.
- `isSymbolRefDifferenceFullyResolved` and `isSymbolRefDifferenceFullyResolvedImpl` implement the default policy that `A - B` is absolute when both symbols are in the same section. The comment explicitly scopes this to ELF and COFF.
- `addFileName` stores the filename plus current assembler symbol count, so file entries are correlated with assembly progress.
- `MCObjectTargetWriter::reportError` forwards diagnostics through `MCContext`.

Dependencies/integration:
- Tied directly to `MCAssembler` via `Asm`; most state derives from current assembly session.
- Used by concrete object writers to decide whether relocations are needed and to accumulate per-file metadata such as `.file` entries and addrsig info.

Risks:
- The default same-section symbol-difference rule is intentionally simplistic; targets with stricter semantics must override or risk silently misclassifying relocatable expressions as absolute.
- Because `recordRelocation` is empty here, a concrete writer that forgets to override relocation handling will compile but emit incomplete relocation behavior.

Study notes:
- This file is small but policy-critical: it defines the baseline “can I fold this expression now?” rule for object emission.
- The fields reset here match feature hooks exposed by `MCObjectStreamer` (`emitFileDirective`, `emitAddrsig`, profile data).
