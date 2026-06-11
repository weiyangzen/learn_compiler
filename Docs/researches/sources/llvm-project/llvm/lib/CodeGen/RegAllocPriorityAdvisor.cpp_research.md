# Research: sources/llvm-project/llvm/lib/CodeGen/RegAllocPriorityAdvisor.cpp

Source group: `group-006300-4bfad6f00929`
Grouped report: `Docs/researches/groups/group-006300-4bfad6f00929_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RegAllocPriorityAdvisor.cpp`
- Purpose: provider-selection glue for register-allocation priority advisors, covering default, dummy, development, and release modes across legacy and new pass managers.
- Important symbols/config: hidden CLI option `regalloc-enable-priority-advisor`; provider classes `DefaultPriorityAdvisorProvider` and `DummyPriorityAdvisorProvider`; legacy analyses `DefaultPriorityAdvisorAnalysisLegacy` / `DummyPriorityAdvisorAnalysis`; `RegAllocPriorityAdvisorAnalysis::initializeProvider`; `callDefaultCtor` specialization.
- Dependencies: `RegAllocPriorityAdvisor.h`, `RegAllocGreedy.h`, `SlotIndexesWrapperPass`, LLVM pass initialization, and optional `LLVM_HAVE_TFLITE` support for development-mode ML-backed advisors.
- Integration role: this file does not rank intervals itself; it decides which advisor implementation greedy RA receives and ensures required analysis wiring exists for both PMs.
- Risks: mode selection is process-global via `cl::opt`; unavailable requested modes silently degrade to default with an emitted context error; lazy provider initialization means behavior depends on build flags and first-use path.
- Study notes: the constructor of `RegAllocPriorityAdvisor` shows the exact greedy allocator state surfaced to advisors: `LiveIntervals`, `VirtRegMap`, `MachineRegisterInfo`, `TargetRegisterInfo`, `RegisterClassInfo`, and two policy booleans.
