# Research: sources/llvm-project/lld/ELF/MarkLive.h

## Purpose
`MarkLive.h` declares the ELF section-garbage-collection entry point. It exposes a template function that marks reachable input sections live for each ELF word-size/endianness variant.

## Important APIs/Data Structures
- `template <class ELFT> void markLive(Ctx &);` is the public API. The `ELFT` template selects the correct ELF relocation and addend formats while sharing the same liveness algorithm.
- `Ctx` is forward-declared and supplies command-line options, input sections, symbol table, script roots, EH-frame sections, and shared-library state.

## Control Flow
The linker invokes `markLive<ELFT>` after input sections and relocations are available and before writer output selection. If `--gc-sections` is disabled, the implementation keeps sections and only updates needed shared-library state. If enabled, it clears liveness on input sections, traces roots through relocation edges, then leaves live bits set for later layout/writer phases.

## Dependencies
The header has no heavy includes beyond include guards and the `Ctx` forward declaration. The implementation depends on input files, input sections, linker scripts, symbol table, symbols, synthetic sections, target relocation helpers, and LLVM parallel utilities.

## Integration Points
`LinkerScript` supplies KEEP and script-referenced symbol roots. `InputSectionBase::partition` stores liveness. `SharedFile::isNeeded` is updated based on live references to shared symbols. Writer and section assignment later skip dead sections.

## Risks
The API is template-based, so all used `ELFT` variants must be explicitly instantiated by the implementation. Calling it before relocations or EH-frame preprocessing are ready would lose edges. Later phases must respect `InputSectionBase::isLive()`.

## Test/Build Signals
Signals include `--gc-sections` tests for every ELF class, KEEP/linker-script roots, shared-library `DT_NEEDED` pruning, `.eh_frame` retention, SHF_GNU_RETAIN, section groups, SHF_LINK_ORDER metadata, and `--why-live` diagnostics.
