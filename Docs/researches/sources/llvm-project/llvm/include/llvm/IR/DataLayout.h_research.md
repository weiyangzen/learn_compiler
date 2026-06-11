# Research: sources/llvm-project/llvm/include/llvm/IR/DataLayout.h

Source group: `group-006199-0581b37ef751`
Grouped report: `Docs/researches/groups/group-006199-0581b37ef751_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/DataLayout.h`
- Purpose: declares `llvm::DataLayout`, LLVM’s central ABI/layout model for sizes, alignments, pointer representations, mangling-related prefixes, and struct layout caching.
- Important symbols: `PrimitiveSpec` and `PointerSpec` store parsed layout rules; `PointerSpec` is especially important because it models fat/non-integral/unstable pointers, external state, address-space names, and null bit patterns.
- Parsing/configuration: layout is built from a target data-layout string; `DataLayout(StringRef)` aborts on malformed input, while `parse(StringRef)` returns `Expected<DataLayout>`. Private parsers split work across primitive, aggregate, pointer, and whole-layout specifiers.
- Key query surface: pointer sizes/alignment (`getPointerSize*`, `getIndexSize*`, `getPointerABIAlignment`, `getPointerPrefAlignment`), type sizes/alignment (`getTypeSizeInBits`, `getTypeAllocSize`, `getABITypeAlign`, `getPrefTypeAlign`), legal integer widths, address/index integer types, GEP offset helpers, and global preferred alignment.
- Non-integral-pointer model: `isNonIntegralAddressSpace`, `hasUnstableRepresentation`, `hasExternalState`, `mustNotIntroduceIntToPtr`, and `mustNotIntroducePtrToInt` expose constraints passes must respect for targets like CHERI-style or fat-pointer systems.
- Caching/integration: `LayoutMap` and `StructLayout` provide lazy struct-offset computation; `StructLayout` stores total size, alignment, padding flag, and per-element offsets using trailing objects.
- Inline implementation highlight: `getTypeSizeInBits(Type *Ty)` is defined here and dispatches on `TypeID`, including special handling for arrays, structs, scalable/fixed vectors, pointers by address space, and `TargetExtType` via `getLayoutType()`.
- Dependencies visible here: `Type`, `DerivedTypes`, `Alignment`, `TypeSize`, `TrailingObjects`, `APInt`, and error utilities. This file is foundational for IR analysis, codegen preparation, and any pass that reasons about memory layout.
- Risks: default-vs-explicit address-space behavior can hide bugs; pointer representation width may differ from address/index width; scalable-vector sizes require `TypeSize` rather than raw integers; using the string constructor on untrusted layout strings is unsafe because it aborts on parse failure.
- Study notes: separate “representation size” from “address/index size” when reading callers. The non-standard address-space APIs are the most semantically loaded part of the header.
