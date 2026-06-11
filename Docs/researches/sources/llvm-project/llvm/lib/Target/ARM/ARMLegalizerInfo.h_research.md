# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMLegalizerInfo.h

Source group: `group-006481-b86f04d057a8`
Grouped report: `Docs/researches/groups/group-006481-b86f04d057a8_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMLegalizerInfo.h`

Purpose: declaration of ARM’s GlobalISel legalizer info and the data structures used to map floating-point compare predicates onto one or more runtime libcalls.

- Important symbols/configuration: `ARMLegalizerInfo : LegalizerInfo`; override `legalizeCustom`; private libcall-setup helpers; `FCmpLibcallInfo` pairs an `RTLIB::Libcall` with a post-call integer predicate; `FCmpLibcallsList` and indexed maps `FCmp32Libcalls`/`FCmp64Libcalls`; `getFCmpLibcalls`.
- Dependencies: `LegalizerInfo`, `GISelChangeObserver`, `RuntimeLibcallUtil`, `llvm::CmpInst`, and forward-declared `ARMSubtarget`.
- Integration role: defines the ABI/runtime contract used by `ARMLegalizerInfo.cpp` to lower unsupported FP compares and other custom ops in GlobalISel.
- Risks: the header comment/file guard names still say “machine legalizer” and use `ARMMACHINELEGALIZER_H`, which is harmless but dated. The libcall mapping model assumes at most two libcalls combined by OR; extending to more complex predicate synthesis would require interface changes.
- Study notes: useful mainly for understanding the FCmp abstraction; the behavior lives in the `.cpp`.
