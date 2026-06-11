# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/JITLink.cpp

Source group: `group-006332-235fce3fb8b3`
Grouped report: `Docs/researches/groups/group-006332-235fce3fb8b3_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/JITLink.cpp`
- Purpose: core JITLink runtime utilities and top-level object-format dispatch.
- Important symbols/config: `JITLinkError` and its temporary `std::error_category`; formatting helpers (`getGenericEdgeKindName`, `getLinkageName`, `getScopeName`, `printEdge`); graph dump/splitting helpers; top-level `createLinkGraphFromObject` and `link`.
- Dependencies: format-specific front doors (`COFF.h`, `ELF.h`, `MachO.h`, `XCOFF.h`) and several target headers only for helper creators like `getAnonymousPointerCreator`.
- Integration role: central glue layer. It picks object readers by magic/object format, creates absolute-symbol graphs, provides block/symbol pretty-printing for debug output, and exposes architecture-sensitive anonymous pointer / jump-stub creators.
- Risks: `makeTargetOutOfRangeError` prints the fixup address using `E.getTarget().getAddress()` in the final line, which reads odd from the visible code; `splitBlockImpl` mutates symbol sizes/offsets and edge placement directly, so downstream invariants depend on correct ordering and caching.
- Study notes: `LinkGraph::dump` is very useful for understanding backend output. Also note that `link` dispatches purely on `Triple::ObjectFormat`, not file magic.
