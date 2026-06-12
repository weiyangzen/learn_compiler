# Research: sources/llvm-project/lld/ELF/BPSectionOrderer.cpp

## Purpose

This file adapts lld ELF input sections and symbols to the common Balanced Partitioning section-ordering implementation. The goal is to compute a section order that can improve startup locality and compressed output size for function and data sections.

## Important APIs/data structures

`BPOrdererTraits<BPOrdererELF>` binds the generic `lld::BPOrderer` template to ELF types: `InputSectionBase` as `Section` and `Defined` as `Defined`.

`BPOrdererELF` inherits `lld::BPOrderer<BPOrdererELF>` and provides ELF-specific hooks: section size, code-section detection, section name, symbol lookup for a section, content hash extraction, symbol name, symbol value, and symbol size. It stores `DenseMap<const InputSectionBase *, Defined *> secToSym`.

The exported API is `elf::runBalancedPartitioning`, returning `DenseMap<const InputSectionBase *, int>` order values.

## Control flow

`runBalancedPartitioning` builds a candidate section vector and a root-symbol-to-section-index map. Its local `addSection` lambda accepts only `Defined` symbols in live regular `InputSection`s with nonzero size and materialized content. It skips section symbols, discarded sections, ICF-folded/dead sections, `.bss`-style sections without content, and duplicate sections already associated with a symbol.

The function scans both global symbols from `ctx.symtab` and local symbols from every object file. It records root-symbol names using `utils::getRootSymbol`, which lets the partitioner correlate profile symbols with sections. It then delegates the actual ordering algorithm to `orderer.computeOrder`.

`BPOrdererELF::getSectionHashes` computes content hashes as 4-byte little-endian sliding windows plus the trailing bytes shorter than the window, sorts them, and removes duplicates. These hashes are used by the generic partitioner for compression-aware ordering.

## Dependencies

The file depends on `BPSectionOrderer.h`, ELF input file/section/symbol table headers, `Symbols.h`, the included implementation file `lld/Common/BPSectionOrdererBase.inc`, and LLVM endian utilities.

## Integration points

The function declared in `BPSectionOrderer.h` is called by the ELF linker when balanced partitioning options request startup or compression ordering. It consumes linker-global symbol and object-file state from `Ctx` and returns an order map compatible with the writer’s section ordering machinery.

## Risks

Only one `Defined` symbol is retained per section, so sections with multiple symbols are represented by the first accepted symbol. Hashing content as little-endian 32-bit windows is a compression heuristic, not semantic analysis. Candidate filtering assumes ICF-folded sections are already not live. Ordering quality depends on `-ffunction-sections`/`-fdata-sections` and on symbol-root naming matching the profile.

## Test/build signals

This source is built into `lldELF`. Useful validation includes balanced-partitioning option tests, profile-to-section mapping tests, local and global symbol coverage, compression-sort tests, live/discarded/ICF filtering tests, and deterministic output-order checks.
