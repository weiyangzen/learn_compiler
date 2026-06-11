# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedOryon.td

Source group: `group-006418-6c33edde8bc5`
Grouped report: `Docs/researches/groups/group-006418-6c33edde8bc5_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedOryon.td`
- **Purpose:** Defines a complete post-RA scheduling model for Qualcomm Oryon CPU 001, mostly for scalar, LSU, FP/Neon/SIMD, crypto, and pointer-auth instruction classes visible in the file.
- **Important symbols/configuration:** `OryonModel` is 14-wide with a 376-entry micro-op buffer, 4-cycle loads, 13-cycle branch mispredicts, `PostRAScheduler = 1`, and `CompleteModel = 1`. Resources are modeled as 16 issue ports plus cross-domain “super” resources for integer<->FP move paths (`ORYONI4FP0`, `ORYONFP0I4`, etc.), then grouped into `ORYONI*`, `ORYONLD`, `ORYONST`, `ORYONFP*`.
- **Dependencies/integration:** Uses the standard TableGen scheduler framework but intentionally marks most generic AArch64 `WriteRes` classes unsupported, forcing explicit `InstRW` coverage. Integration is through hand-written latency/uop/resource definitions like `ORYONWrite_4Cyc_LD`, `ORYONWrite_3Cyc_I45`, `ORYONWrite_V2I_6Cyc_FP01`, then long instruction tables organized by IXU, LSU, and VXU.
- **Notable mechanics:** Unlike Olympus, this file avoids generic alias-based modeling and instead encodes many instruction families directly. It tracks micro-op count for structured ASIMD loads/stores, models cross-cluster FMOV/convert paths separately, and uses `ReleaseAtCycles` for divide, crypto, and multi-resource FP throughput.
- **Risks/study notes:** The file itself admits uncertainty: comments mention skipped generic definitions, “later implementation” for `ReadAdvance`, and possible resource inaccuracies. There are visible copy/paste or naming oddities (`Falkor` comment, `ORYONFP1` grouped on `ORYONP14FP2`, unsupported PA/SVE features despite PAU instruction entries). Study it as a pragmatic first-pass model, not a minimal or obviously cleaned-up one.
