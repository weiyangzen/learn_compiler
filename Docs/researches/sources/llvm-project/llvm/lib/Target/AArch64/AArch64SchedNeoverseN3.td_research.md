# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedNeoverseN3.td

Source group: `group-006415-4dcfeff8f0e3`
Grouped report: `Docs/researches/groups/group-006415-4dcfeff8f0e3_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedNeoverseN3.td`
- Purpose: Neoverse N3 scheduling model, structurally similar to N2 but with materially different timings and throughput assumptions, especially for divides/square roots, PAC, gather/scatter, and several SVE/FP paths.
- Important configuration: `NeoverseN3Model` uses `IssueWidth=5`, `MicroOpBufferSize=160`, `LoadLatency=4`, `MispredictPenalty=10`, `LoopMicroOpBufferSize=16`, `CompleteModel=1`. Unsupported features match N2’s list. Comments explicitly say some machine constants are copied from N2/Cortex-A57.
- Resource model: still 13 issue pipelines, but no dedicated flag resource is declared. Groups mirror N2 (`N3UnitV/M/L/I`) and add `N3UnitVL` for modeling SVE gather-load throughput. There is also an intentionally unused overlapping `ProcResGroup` added solely to satisfy TableGen’s overlap checker.
- Key symbols: `N3Write_*` families cover many specialized shapes; notable oddities include `N3Write_4c` as a zero-µop placeholder used for `WriteLDHi`, zero-cost/zero-move variants (`N3Write_0or1c_1I`, `N3Write_0or2c_1V`, `N3Write_0or2c_1M`), and a `ScaledIdxPred`-controlled `N3WriteSTRQro`. Forwarding definitions mirror N2’s breadth but use N3-specific latency choices (`N3Wr_*`, `N3Rd_*`).
- Dependencies: depends on the same scheduling DSL plus predicates like `NeoverseZeroMove`, `NeoverseAllActivePredicate`, `IsReg3ZeroPred`, `ScaledIdxPred`, `IsCheapLSL`. Opcode dependencies include PAC, MTE, BF16, crypto, and large SVE instruction families.
- Integration role: this file supplies N3-specific performance semantics to LLVM’s AArch64 scheduler. It reuses the same generic `Write*` vocabulary as N2, but changes enough per-op detail that a separate model is required rather than minor patching.
- Coverage notes: it includes scalar, ASIMD/FP, PAC, tag ops, crypto, CRC, and a large SVE section. Several comments highlight architectural shifts from N2: scalar and vector divide/sqrt paths are described as fully pipelined rather than iterative, which directly changes `ReleaseAtCycles`/resource blocking behavior.
- Risks: multiple comments note copied values or modifications from N2, so fidelity depends on external validation; workaround constructs like the dummy overlapping `ProcResGroup` and zero-µop latency carriers are easy to misread; regex buckets remain brittle; absence of a flags resource versus N2 means flag-setting behavior must be interpreted from explicit op mappings, not a separate unit.
- Study notes: compare against N2 rather than reading in isolation. High-value diffs are the resource declarations, PAC timings, fully pipelined divide/sqrt comments, gather/scatter load/store resource shapes, and SVE predicate zero-cost shortcuts such as `PFALSE` and `PTRUE` handling.
