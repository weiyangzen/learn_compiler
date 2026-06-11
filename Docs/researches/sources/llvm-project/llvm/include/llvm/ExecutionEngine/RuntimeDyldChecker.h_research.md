# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/RuntimeDyldChecker.h

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/RuntimeDyldChecker.h`
- Purpose: declarative verifier for RuntimeDyld relocation correctness, using an expression language over symbols, sections, instruction operands, and memory contents.
- Core API: `RuntimeDyldChecker` constructor takes callback set for symbol/section/stub/GOT lookup plus target properties (`endianness`, `Triple`, `CPU`, `SubtargetFeatures`); public methods are `check`, `checkAllRulesInBuffer`, `getSectionAddr`, and `getSectionLoadAddress`.
- `MemoryRegionInfo`: compact descriptor for either real content or zero-fill plus target address and target-specific flags.
- Expression model: documented grammar supports equality checks, pointer arithmetic, bit slicing, memory dereference by byte width, `decode_operand`, `next_pc`, `stub_addr`, `got_addr`, and `section_addr`.
- Integration role: intended for test frameworks and dyld validation tools rather than production linking; implementation is hidden behind `RuntimeDyldCheckerImpl`.
- Dependencies: ORC symbol string pool, endian helpers, target parser components, JIT symbol address type.
- Risks/study notes: much behavior is callback-defined, so checker precision depends on host-provided symbol/section metadata; `MemoryRegionInfo` uses one-bit `Initialized` plus pointer-null meaning zero-fill, so misuse of constructors/setters would be easy if extended carelessly.
