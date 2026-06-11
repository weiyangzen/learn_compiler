# Research: sources/llvm-project/llvm/include/llvm/IR/Mangler.h

Source group: `group-006215-ed410e17fc55`
Grouped report: `Docs/researches/groups/group-006215-ed410e17fc55_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/Mangler.h`
- Purpose: Declares LLVM’s backend-facing symbol name mangling utilities.
- Important symbols/configuration:
  - `Mangler` stores `AnonGlobalIDs` so anonymous globals receive stable repeated names within a mangling session.
  - Overloads of `getNameWithPrefix` support `GlobalValue*` and raw `Twine` names, writing to `raw_ostream` or `SmallVectorImpl<char>`.
  - COFF-specific helpers emit linker flags for globals / `used` globals.
  - ARM64EC helpers provide mangling/demangling checks and conversions.
  - `HybridPatchableTargetSuffix` is a temporary workaround constant for an upstream linker issue; comment documents the bug context.
- Dependencies: `DataLayout`, `GlobalValue`, `Triple`, `Twine`, output containers/streams.
- Integration role: Sits between IR symbol naming and target/object-file conventions, especially for private labels, COFF metadata, and ARM64EC naming rules.
- Risks:
  - Name stability for anonymous globals depends on reuse of the same `Mangler` instance.
  - ARM64EC detection helper assumes `Name[0]` is valid; callers should not pass empty strings unless higher-level code guarantees non-empty.
- Study notes: Inspect implementation for target-specific prefix rules and anonymous-global numbering policy.
