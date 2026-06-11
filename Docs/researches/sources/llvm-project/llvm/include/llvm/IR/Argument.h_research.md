# Research: sources/llvm-project/llvm/include/llvm/IR/Argument.h

Source group: `group-006197-d14106ea24d3`
Grouped report: `Docs/researches/groups/group-006197-d14106ea24d3_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/Argument.h`
- Purpose: definition of `llvm::Argument`, the SSA value representing a formal function parameter.
- Important symbols: `Argument(Type*, Name, Function*, ArgNo)`, `getParent`, `getArgNo`, extensive attribute-query APIs (`hasNonNullAttr`, `getDereferenceableBytes`, `getRange`, `hasByValAttr`, `hasSwiftSelfAttr`, `hasNoAliasAttr`, etc.), attribute mutation APIs (`addAttrs`, `addAttr`, `removeAttr`, `removeAttrs`), and `classof`.
- Dependencies: `Value`, `Attributes.h`, `Twine`, `AttributeMask`, `ConstantRange`, `DataLayout`, `MaybeAlign`, `std::optional`.
- Integration role: bridges per-parameter attributes from `Function`/`AttributeList` into a value-centric API used by IR analyses and transforms.
- Risks: many queries assume the argument has a parent function; attribute semantics are nuanced (`nonnull` comment distinguishes poison/undef handling, copy-by-value APIs distinguish stack-copy versus in-memory ABI type); mutating attributes changes ABI/optimization contracts.
- Study notes: this header is heavily attribute-centric. The helper family around byval/byref/inalloca/preallocated captures both calling-convention ABI details and aliasing/memory-model information.
