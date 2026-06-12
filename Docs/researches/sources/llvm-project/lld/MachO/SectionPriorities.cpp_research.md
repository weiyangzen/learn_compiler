# Research: sources/llvm-project/lld/MachO/SectionPriorities.cpp

## Purpose
`SectionPriorities.cpp` builds input-section and cstring ordering priorities from order files, call graph profile data, and balanced-partitioning options. It improves locality, startup behavior, and compression by assigning sortable priority numbers to input sections and string pieces.

## Important APIs/Data Structures
- `PriorityBuilder priorityBuilder` is the global builder instance.
- `CallGraphSort` consumes a `MapVector<SectionPair, uint64_t>` and implements call-chain clustering using `Cluster` records, `Edge` best-predecessor data, density calculations, union-find leaders, and page-size cluster limits.
- `PriorityBuilder::SymbolPriorityEntry` stores an any-object-file priority and object-file-specific priorities.
- `priorities` maps root symbol names to symbol priorities; `cStringPriorities` maps 31-bit cstring hashes to priorities.
- `callGraphProfile` aggregates weighted edges between canonical input sections.
- `forEachStringPiece()` visits live cstring pieces either in input order or sorted by order-file priority.

## Control Flow
`parseOrderFile()` reads lines, strips comments, filters by optional CPU prefix, extracts optional object-file qualifiers, and stores symbol or `CSTR;` hash priorities with increasing order-file priority values. `extractCallGraphProfile()` walks object files and accumulates profile edges, ignoring edges involving symbols already covered by an order file. `buildInputSectionPriorities()` first uses balanced partitioning or call-graph sorting when configured, then overlays order-file symbol priorities by taking the minimum priority for each section. `forEachStringPiece()` applies cstring order-file priorities before invoking the caller's callback.

## Dependencies
- Includes `BPSectionOrderer.h`, `Config.h`, `InputFiles.h`, `Symbols.h`, and `Target.h`.
- Uses global `inputFiles`, `config`, and `target`.
- Uses LLVM utilities for maps, path basename handling, time tracing, sorting, line parsing, and `xxh3_64bits`.

## Integration Points
- Output-section layout uses the resulting `DenseMap<const InputSection *, int>` to order input sections within concat output sections.
- CString synthetic sections call `forEachStringPiece()` while assigning string offsets, so order files can affect literal layout.
- Balanced partitioning is selected by `config->bpStartupFunctionSort`, `bpFunctionOrderForCompression`, `bpDataOrderForCompression`, or explicit compression sort specs.
- `--print-symbol-order` is emitted from call-graph clustering when requested.

## Risks
- Order-file parsing is intentionally permissive but subtle because symbol names may contain colons; CPU and object-file detection must avoid mis-splitting names.
- Priority values begin at `INT_MIN`; consumers must preserve the convention that lower numbers sort earlier while some comments describe section layout as higher priority closer to front.
- Call-graph clustering ignores edges across output sections to avoid impossible adjacency, so profile impact depends on earlier output-section assignment.
- `SymbolPriorityEntry::getPriority()` compares object-file basenames and archive-member spellings, which may collide for similarly named files.
- Cstring hash matching uses a 31-bit hash; hash collisions are possible and would mis-prioritize literals.

## Test/Build Signals
- Tests should cover order-file symbols with CPU prefixes, archive member names, comments, cstring hashes in decimal/hex, and duplicate entries.
- Profile-sort tests should verify section ordering, `--print-symbol-order`, and behavior when an order file suppresses profile edges.
- Balanced-partitioning option tests should verify that BP takes precedence over call-graph sorting when enabled.
- CString layout tests should check ordered literals, unordered tail handling, and forced input-order behavior.
