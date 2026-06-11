# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedNeoverseV3AE.td

Source group: `group-006417-76b8fb7940c8`
Grouped report: `Docs/researches/groups/group-006417-76b8fb7940c8_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedNeoverseV3AE.td`

- Purpose: sibling scheduling model for Neoverse V3AE, structured almost identically to the V3 file but tuned for a different execution resource mix. It provides the same style of complete latency/resource mappings across scalar, FP/ASIMD, SVE, BF16, crypto, PAC, and memory instructions.
- Important configuration: `NeoverseV3AEModel` keeps the same global machine parameters as V3 (`IssueWidth = 10`, `MicroOpBufferSize = 320`, `LoadLatency = 4`, `MispredictPenalty = 10`, `LoopMicroOpBufferSize = 16`, `CompleteModel = 1`) and the same `UnsupportedFeatures` list, so the major architectural distinction is not front-end width but execution-resource layout.
- Important symbols: the defining difference is the smaller FP/ASIMD fabric: 19 issue pipelines total and only two vector units (`V3AEUnitV0`, `V3AEUnitV1`) instead of V3’s four. Accordingly, vector write classes collapse from V3’s specialized groups (`V01`, `V02`, `V13`) into simpler `V`, `V0`, and `V1` forms, and many multi-vector store/load patterns use reduced resource tuples such as `V3AEWrite_4c_4SA_4V` where V3 used larger counts.
- Dependencies: same LLVM TableGen scheduling framework and external predicate/read-write definitions as the V3 model. The file is effectively a parallel schedule description, so correctness also depends on instruction names and generic write/read classes staying aligned with the rest of the AArch64 backend.
- Integration role: this file lets LLVM select a distinct microarchitectural model for Neoverse V3AE without changing instruction semantics. It plugs into the same scheduling machinery as V3 but encodes different port pressure and forwarding behavior, especially for FP/ASIMD and SVE-heavy code where fewer vector pipes materially change throughput assumptions.
- Risks and study notes: the file is a near-clone of `AArch64SchedNeoverseV3.td`, which makes copy-drift a primary maintenance risk. It also carries the same “copied from older cores” and “not specified / unsure” comments, so some timings are approximations rather than first-principles measurements. For study, compare this file directly against V3 around resource declarations and vector-related `V3AEWrite_*` classes first; that reveals most of the meaningful architectural differences quickly.
