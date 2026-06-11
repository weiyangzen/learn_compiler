# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedKryoDetails.td

Source group: `group-006414-eaf3aed2c368`
Grouped report: `Docs/researches/groups/group-006414-eaf3aed2c368_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedKryoDetails.td`
- Purpose: fine-grained Kryo scheduler refinement with hundreds of explicit `SchedWriteRes` and `InstRW` mappings for scalar, FP, SIMD, crypto, loads/stores, and atomics-like forms.
- Important symbols/configuration: the file defines many bespoke `KryoWrite_*` resources whose names encode latency, resource mix, reservation quirks, and apparent trace suffixes like `_138ln`; examples include scalar ALU, multiply/divide, FP divide/sqrt, vector arithmetic, and extremely detailed structured load/store forms.
- Dependencies: consumes `KryoUnitX/Y/XY/LS` from `AArch64SchedKryo.td`, and depends on shared scheduler symbols like `WriteAdr`, `WriteLDHi`, `ReadI`, `ReadISReg`, `ReadIEReg`. Unlike Falkor, no custom predicate or forwarding definitions are introduced here; mappings sometimes reference generic reads/writes directly.
- Integration role: this is the real Kryo instruction scheduler. It overrides the coarse model with form-specific latencies and resource usage for large parts of AArch64, especially NEON/ASIMD, FP conversions, table lookup/shuffle ops, and the very large family of lane/replicate/structured load-store instructions.
- Risks: maintenance burden is very high because many entries are near-duplicate shape variants separated only by element width or post-indexing; some definitions use `WriteAdr` in `InstRW` sequences, so address-update cost is modeled compositionally and can be easy to misread; there is no visible organizing comment beyond the file header, so understanding intent requires pattern recognition across names.
- Study notes: read by opcode family rather than top-to-bottom. The file appears organized in long blocks: vector integer, FP/FP-SIMD, loads, stores, crypto, scalar arithmetic. Pay attention to whether a mapping uses `KryoUnitXY` versus `KryoUnitX`, because that is one of the main signals for execution-pipe pressure in this model.
