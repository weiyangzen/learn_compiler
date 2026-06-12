# Research: sources/llvm-project/lld/ELF/Symbols.h

## Purpose

`Symbols.h` defines the ELF linker's compact symbol object model. It declares the base `Symbol` class, concrete symbol kinds, relocation/GOT/PLT flag bits, symbol allocation storage, and the key APIs used by symbol resolution, writer passes, diagnostics, and dynamic linking metadata generation.

## Important APIs and Data Structures

The `Symbol` base class stores the originating `InputFile *`, name pointer and size, ELF type/binding/visibility fields, symbol kind, preemptibility/export/use state, version information, GOT/PLT auxiliary indexes, dynamic symbol index, atomic relocation flags, and several target/linker-specific bits.

`Symbol::Kind` distinguishes placeholder, defined, common, shared, undefined, and lazy symbols. Predicate helpers such as `isDefined`, `isUndefined`, `isCommon`, `isShared`, `isLazy`, `isWeak`, `isLocal`, `isTls`, `isFunc`, and `isGnuIFunc` provide fast classification.

Resolution APIs are declared on `Symbol`: `mergeProperties`, overloads of `resolve`, `extract`, `checkDuplicate`, and private `shouldReplace`. Address and table APIs include `getVA`, `getGotVA`, `getGotOffset`, `getGotPltVA`, `getGotPltOffset`, `getPltVA`, `getSize`, `getOutputSection`, and GOT/TLS index accessors through `ctx.symAux`.

Concrete classes are `Defined`, `CommonSymbol`, `Undefined`, `SharedSymbol`, and `LazySymbol`. `Defined` carries value, size, and defining `SectionBase *`; `CommonSymbol` carries alignment and size; `Undefined` carries discarded-section and non-prevailing state; `SharedSymbol` carries DSO value, size, and alignment; `LazySymbol` represents archive or start-lib members not yet extracted.

`SymbolUnion` is a fixed-size aligned storage union for all concrete symbol kinds. `makeDefined` allocates a standalone `Defined` in the specific allocator. Public free functions include `toStr`, stream insertion, `printTraceSymbol`, `reportDuplicate`, `maybeWarnUnorderableSymbol`, `computeIsPreemptible`, and `parseVersionAndComputeIsPreemptible`.

Flag bits such as `USED`, `NEEDS_GOT`, `NEEDS_PLT`, `NEEDS_COPY`, `NEEDS_TLSDESC`, `NEEDS_TLSGD`, `NEEDS_TLSIE`, and AArch64 auth variants are stored in `std::atomic<uint16_t> flags` and set by relocation scanning.

## Control Flow

Symbols are usually allocated as placeholder `SymbolUnion` storage by `SymbolTable::insert`, then overwritten in place by concrete symbol observations. The `overwrite` helper updates core identity fields and preserves existing merged visibility. Concrete `overwrite` methods then copy kind-specific payload fields.

Relocation scanning sets flag bits and may call `allocateAux` so later synthetic sections can assign GOT, PLT, TLS descriptor, and TLS GD indexes. `get*Idx` accessors read these indexes from `ctx.symAux`.

Version and export processing updates `versionId`, `versionScriptAssigned`, `isExported`, `inDynamicList`, and `isPreemptible`. Writer passes then serialize symbol entries using final binding, type, visibility, value, size, and section.

Lazy symbols remain placeholders for archive members until an undefined reference or Fortran common handling requires extraction. Common symbols are temporary after resolution and are expected to be converted to regular defined symbols before writer paths that assume no common symbols remain.

## Dependencies

The header includes `Config.h`, LLD common LLVM aliases and memory helpers, LLVM dense maps, LLVM ELF object definitions, compiler support, and `<tuple>`. It forward-declares major ELF linker types such as `Ctx`, `InputFile`, `SectionBase`, `InputSectionBase`, and `OutputSection`.

The implementation relies on ELF constants from `llvm::ELF`, `Ctx` for auxiliary storage and target/output state, and LLD's specific allocator for stable symbol storage.

## Integration Points

`SymbolTable` owns the canonical global symbols and invokes the resolution methods declared here. `InputFiles` constructs concrete symbol instances from object, shared-object, archive, bitcode, and linker-created inputs.

`SyntheticSections.cpp` reads symbol fields to emit `.dynsym`, `.symtab`, hash tables, version tables, GOT/PLT sections, and dynamic relocations. Relocation scanning uses the flag bits to decide which synthetic entries and dynamic relocations are needed.

Target-specific code uses shared bits for PPC64 TOC restore and AArch64 memory tagging. Diagnostics across the linker use `toStr`, `operator<<`, and duplicate/unorderable reporting APIs.

## Risks

The symbol layout is performance-critical and size-constrained. `SymbolUnion` has a soft 64-byte limit enforced in `Symbols.cpp`; adding fields can increase memory footprint for every global symbol in large links.

The base copy constructor and overwrite logic use `memcpy`-style raw copying in selected places because symbol types are trivially destructible. New non-trivial fields would violate those assumptions.

Several booleans have overloaded or target-specific meanings, especially `archSpecificBit`. New uses must not overlap architectures that can be active together.

The distinction between `binding`, computed output binding, `visibility`, `versionId`, `isExported`, and `isPreemptible` is easy to conflate. Incorrect updates can cause wrong symbol table emission or dynamic relocation choices.

Atomic `flags` are used because relocation scanning can be parallel. New flag manipulation must preserve relaxed atomic semantics or provide stronger synchronization where needed.

## Test and Build Signals

Compilation with assertions should catch size/alignment regressions in `SymbolUnion` and invalid flag assumptions. LLD ELF tests should cover every symbol kind and transition among undefined, lazy, shared, common, and defined states.

Output tests should inspect symbol values, section indexes, bindings, visibility, versions, GOT/PLT indexes, copy relocations, TLS entries, PPC64/AArch64-specific bits, and dynamic symbol indexes. Threaded relocation-scan tests or sanitizer builds are useful for flag and auxiliary-index races.
