# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldChecker.cpp

Source group: `group-006338-be06e308a925`
Grouped report: `Docs/researches/groups/group-006338-be06e308a925_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldChecker.cpp`
Purpose: implements the RuntimeDyld test/checker expression engine plus target-aware instruction decoding helpers.

Important symbols/configuration:
- `RuntimeDyldCheckerExprEval` parses and evaluates a small expression language:
  - equality assertions `LHS = RHS`
  - binary ops `+`, `-`, `&`, `|`, `<<`, `>>`
  - dereference `*{size}<expr>`
  - bit slices `<expr>[high:low]`
  - builtins `decode_operand`, `next_pc`, `stub_addr`, `got_addr`, `section_addr`
- `ParseContext` distinguishes “inside load” (local linker memory) from remote target addresses.
- `TargetInfo` bundles MC disassembler/printer dependencies for decoding.
- `RuntimeDyldCheckerImpl::checkAllRulesInBuffer` scans prefixed rules from a `MemoryBuffer`, supporting line continuations with trailing `\`.

Dependencies/integration:
- Depends heavily on MC layer (`TargetRegistry`, `MCDisassembler`, `MCInstPrinter`, etc.) to inspect encoded instructions.
- Uses callback-style symbol/section/stub/GOT queries provided by `RuntimeDyldCheckerImpl`.
- `getTripleForSymbol` switches ARM/thumb decoding based on target flags.

Risks:
- Expression parsing is hand-rolled and intentionally minimal; malformed input produces custom string errors rather than structured diagnostics.
- `evalSliceExpr` computes masks with shifts that assume sane bit ranges.
- Decoder setup failures are printed to `errs()` and treated as evaluation failure.

Study notes:
- This is test infrastructure, but it exposes the assumptions RuntimeDyld tests make about symbol visibility, local-vs-remote addresses, and architecture-specific encodings.
- The builtin functions are the most useful map for understanding what relocation properties the test suite can assert.
