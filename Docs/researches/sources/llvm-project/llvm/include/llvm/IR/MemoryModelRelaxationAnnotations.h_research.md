# Research: sources/llvm-project/llvm/include/llvm/IR/MemoryModelRelaxationAnnotations.h

Source group: `group-006215-ed410e17fc55`
Grouped report: `Docs/researches/groups/group-006215-ed410e17fc55_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/MemoryModelRelaxationAnnotations.h`
- Purpose: API for parsing, building, combining, and checking compatibility of `!mmra` metadata tags on instructions.
- Important symbols/configuration:
  - `MMRAMetadata` models annotations as `DenseSet<std::pair<StringRef, StringRef>>` of `(prefix, suffix)` tags.
  - Constructors load from an `Instruction` or raw `MDNode`.
  - Static builders: `combine`, `getTagMD`, `getMD`, `isTagMD`.
  - Query API: `hasTag`, `hasTagWithPrefix`, iteration, emptiness/size, `print`/`dump`.
  - Compatibility API: `isCompatibleWith` and convenience `checkCompatibility(const Instruction&, const Instruction&)`.
  - `canInstructionHaveMMRAs` gates which instructions are eligible.
- Dependencies: metadata classes, `Instruction`, `LLVMContext`, `raw_ostream`, ADT string/set utilities.
- Integration role: Gives optimizers a structured, metadata-only contract for memory model relaxation constraints without hardcoding tag semantics in every pass.
- Risks:
  - The API deliberately treats tags opaquely; semantic correctness depends on external docs and producer/consumer agreement.
  - Since tags are stored as string pairs, spelling/schema mismatches are easy to create and hard to validate beyond well-formedness.
- Study notes: The key mental model is “set of opaque capability/constraint tags,” not rich typed semantics.
