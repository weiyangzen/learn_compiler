# Research: sources/llvm-project/flang/lib/Semantics/compute-offsets.cpp

## Purpose
This file computes byte sizes, alignments, and offsets for symbols in semantic scopes. It handles derived-type component layout, procedure/data object storage, COMMON blocks, EQUIVALENCE storage association, descriptor sizing, and a target-specific AIX alignment rule for certain `BIND(C)` derived-type components.

## Important APIs/data structures
The exported API is `void ComputeOffsets(SemanticsContext &, Scope &)`, which creates a `ComputeOffsetsHelper` and runs `Compute(Scope &)`.

`ComputeOffsetsHelper` contains the layout state. `SizeAndAlignment` stores a byte size and alignment. `SymbolAndOffset` maps a symbol to a base symbol plus byte offset for EQUIVALENCE resolution. `dependents_` maps dependent symbols to their resolved storage base, and `equivalenceBlock_` tracks total size/alignment for each equivalence block. The helper also maintains current `offset_` and `alignment_` while laying out a scope or common block.

## Control flow
`Compute()` first recurses into child scopes, skips kind-parameterized derived type templates, and avoids reprocessing scopes that already have alignment. It then builds EQUIVALENCE dependencies, resolves them to base symbols, computes sizes for dependent symbols, and records disjoint equivalence block extents. Non-COMMON equivalence blocks are assigned offsets first. Remaining non-COMMON symbols are laid out next, including a special path for generic-specific shadowed procedure pointers. The scope size is aligned to the maximum active alignment, and COMMON blocks are processed afterward unless the scope is a block construct.

`DoCommonBlock()` lays out COMMON block objects, warns on alignment padding, validates EQUIVALENCE interactions across or within common blocks, computes final common size/alignment, and asks the context to check common block conflicts. `DoEquivalenceSet()` chooses a representative object and records offsets of the rest relative to it. `ComputeOffset()` calculates array element and substring byte offsets. `DoSymbol()` assigns size and offset to object/procedure entities. `GetSizeAndAlignment()` handles descriptors, procedure pointers, procedures, and characterized typed objects. `Align()` caps natural alignment at the target maximum.

## Dependencies
The implementation depends on evaluate folding/designator utilities, shape/type characterization, runtime descriptor constants, semantic scope/symbol/type APIs, target characteristics from `SemanticsContext`, and LLVM target parser APIs to detect AIX. It also uses helpers such as `IsDescriptor()`, `IsProcedurePointer()`, `FindCommonBlockContaining()`, `GetStorageAssociations()` indirectly through symbol details, and type-size measurement from evaluate characteristics.

## Integration points
This pass is a foundational semantic layout step. Later initialization and lowering code rely on `Symbol::size()`, `Symbol::offset()`, `Scope::size()`, `Scope::alignment()`, and common block alignment metadata produced here. The DATA initialization path in `data-to-inits.cpp` depends on these offsets when constructing byte images and checking storage-associated initializers.

## Risks
EQUIVALENCE handling is sensitive to offset arithmetic and representative choice; incorrect resolution can create wrong storage association or missed diagnostics. `Align()` uses bit arithmetic that assumes positive power-of-two alignment after target capping. AIX special alignment depends on host default target triple, which may be surprising in cross-compilation contexts. Some code assumes explicit array bounds and computed symbol sizes are available; earlier semantic errors can limit layout precision.

## Test/build signals
Tests should cover ordinary scalar and array layout, derived-type component offsets, descriptors and procedure pointers, EQUIVALENCE with arrays and substrings, EQUIVALENCE conflicts, COMMON block padding warnings, COMMON/EQUIVALENCE illegal backward extension, cross-COMMON storage association errors, and AIX `BIND(C)` derived-type alignment behavior. Build signals include successful linkage with LLVM TargetParser and runtime descriptor APIs.
