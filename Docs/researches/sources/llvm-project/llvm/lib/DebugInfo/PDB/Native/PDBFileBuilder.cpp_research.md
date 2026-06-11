# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/PDBFileBuilder.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/PDBFileBuilder.cpp`
- Main PDB writer/orchestrator over `MSFBuilder`: owns sub-builders for info/DBI/TPI/IPI/GSI, named streams, string table, and injected sources, then commits all content and final build identity.
- Important flows are `finalizeMsfLayout()` (allocates streams, wires dependent indices, emits `/names`, `/LinkInfo`, `/src/headerblock`, `/src/files/...`) and `commit()` (writes streams, then patches `InfoStreamHeader` age/GUID/signature, optionally hashing full file contents with `xxh3_64bits`).
- Integration is with all writer-side components. Risks/study notes: injected source `ObjNI` is hardcoded to `1`; `Info->finalizeMsfLayout()` is intentionally run after named-stream population; build ID generation mutates the just-written info stream in-place.
