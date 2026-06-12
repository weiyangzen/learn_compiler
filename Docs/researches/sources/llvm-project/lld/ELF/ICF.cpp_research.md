# Research: sources/llvm-project/lld/ELF/ICF.cpp

## Purpose

`ICF.cpp` implements Identical Code Folding for ELF input sections. It partitions eligible read-only allocated sections into equivalence classes, repeatedly refines those classes using relocation targets, replaces duplicate sections with canonical representatives, and updates symbols and linker-script section lists after folding.

## Important APIs and Data Structures

- `template <class ELFT> class ICF` owns the folding algorithm for one ELF specialization.
- `ICF::run()` is the main algorithm.
- `isEligible(InputSection *)` filters live, allocated, non-unique, non-synthetic, non-link-order, mostly read-only sections that are safe candidates for folding.
- `segregate(...)` splits an equivalence-class range into smaller ranges using either constant or variable equality.
- `equalsConstant`/`constantEq` compare section flags, size, contents, output section, relocation offsets, relocation types, addends, absolute values, and non-moving relocation targets.
- `equalsVariable`/`variableEq` compare relocation targets by current ICF equivalence class.
- `parallelForEachClass` and `forEachClassRange` process contiguous equivalence-class ranges with optional parallel sharding.
- `elf::doIcf<ELFT>(Ctx &)` is the exported entry point declared in `ICF.h`.

## Control Flow

The algorithm first marks sections referenced by live `.eh_frame` FDEs with LSDA as unique, because folding those functions can change exception semantics. It then walks `ctx.inputSections`, collecting eligible `InputSection` objects and assigning unique IDs to ineligible sections. Candidate sections are initially classified by content hash, and two rounds of relocation-hash propagation reduce class sizes before deeper comparisons.

After sorting sections by equivalence class, `run` calls `segregate` once for constant equality. It then repeatedly calls `segregate` for variable equality until no class splits. The two-slot `eqClass` scheme avoids data races when threads compare classes while other threads write next-iteration class IDs. Once converged, each class with more than one section is folded by replacing later sections with the first section, marking duplicate dependent sections dead, updating global and local `Defined` symbols to point at canonical replacement sections, and removing dead sections from linker-script `InputSectionDescription` lists.

## Dependencies

The file depends on `ICF.h`, `Config.h`, `InputFiles.h`, `LinkerScript.h`, `OutputSections.h`, `SymbolTable.h`, `Symbols.h`, `SyntheticSections.h`, LLVM ELF constants, LLVM parallel utilities, time tracing, `xxhash`, atomics, and sorting. It uses `InputSection`, relocation accessors, `Defined` symbols, output-section parent links, synthetic `.eh_frame`, and linker-script command data.

## Integration Points

`Driver.cpp` invokes `doIcf<ELFT>` after linker-script section assignment and input-section finalization, because ICF must know output-section parents before deciding sections are foldable. `.eh_frame` integration provides LSDA-aware FDE iteration. Symbol-table integration is required to retarget `Defined` symbols and mark folded symbols. Linker-script integration removes folded sections from output descriptions so layout and writing do not include dead duplicates.

## Risks

ICF is correctness-sensitive because two byte-identical sections are not always semantically interchangeable. Preemptible symbols, script-defined placeholders, writable sections, `__start/__stop` C-identifier sections, `.init`, `.fini`, synthetic sections, output-section mismatches, and LSDA-bearing functions must not be folded incorrectly. The parallel algorithm relies on contiguous class ranges and double-buffered equivalence classes; in-place class updates would create races and invalid comparisons. Relocation comparison must handle REL, RELA, and CREL consistently.

## Test and Build Signals

Build signals include template instantiation for ELF32/64 little/big-endian variants. Runtime signals include lld ICF tests for safe/all modes, print-ICF output, relocation equivalence, merge-section relocation targets, preemptible symbols, linker-script output sections, `SHF_LINK_ORDER` dependencies, `.eh_frame` LSDA cases, `keepUnique`, `--gc-sections` interaction, and deterministic output under multi-threaded links.
