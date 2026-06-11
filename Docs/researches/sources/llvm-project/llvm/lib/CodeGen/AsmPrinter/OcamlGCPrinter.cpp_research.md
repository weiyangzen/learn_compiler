# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/OcamlGCPrinter.cpp

Source group: `group-006273-988da98cce3d`
Grouped report: `Docs/researches/groups/group-006273-988da98cce3d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/OcamlGCPrinter.cpp`
- Purpose: emits OCaml 3.10-compatible frametable and companion module boundary symbols.
- Important symbols: `EmitCamlGlobal` manufactures `caml<Module>__<id>` symbols with mangling/prefix handling; `beginAssembly` emits `code_begin`/`data_begin`; `finishAssembly` emits `code_end`, `data_end`, a zero word, and `frametable` containing descriptor count and per-safepoint descriptors.
- Dependencies/configuration: uses `GCMetadata`, `Mangler`, target data layout pointer size, text/data sections, and hard limits enforced via `report_fatal_error` on 16-bit-sized fields (`NumDescriptors`, `FrameSize`, live root counts, stack offsets).
- Integration role: registered under `"ocaml"`; bridges LLVM GC metadata into the exact layout the OCaml runtime expects.
- Risks/study notes: format is intentionally narrow and aborts on oversized functions; module identifier parsing stops at the first `.` and uppercases the first module letter, so symbol naming behavior is tied to module-ID conventions.
