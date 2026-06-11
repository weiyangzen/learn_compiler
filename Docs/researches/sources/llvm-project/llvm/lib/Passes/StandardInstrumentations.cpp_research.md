# Research: sources/llvm-project/llvm/lib/Passes/StandardInstrumentations.cpp

Source group: `group-006374-328eb8cc4c6e`
Grouped report: `Docs/researches/groups/group-006374-328eb8cc4c6e_research.md`

## `sources/llvm-project/llvm/lib/Passes/StandardInstrumentations.cpp`
- Purpose: implementation of standard pass-instrumentation features for the new pass manager: IR printing, changed-IR reporting, pass/analysis tracing, opt-bisect gating, verify-each, crash IR capture, timing, and CFG-preservation validation.
- Important symbols/configuration: many `cl::opt` flags control behavior, including `VerifyAnalysisInvalidation`, `PrintChangedBefore`, `PrintOnCrash`, `PrintPassNumbers`, `IRDumpDirectory`, `DroppedVarStats`, `TestChanged`, and dot-CFG settings. `unwrapIR`, `unwrapModule`, `getIRName`, and `unwrapAndPrint` normalize mixed IR-unit handling.
- Main classes: `ChangeReporter` and `TextChangeReporter` are generic before/after diff frameworks; `IRChangedPrinter`, `IRChangedTester`, `InLineChangePrinter`, and `DotCfgChangeReporter` specialize reporting. `PrintIRInstrumentation`, `PrintPassInstrumentation`, `OptNoneInstrumentation`, `OptPassGateInstrumentation`, `VerifyInstrumentation`, `PreservedCFGCheckerInstrumentation`, `TimeProfilingPassesHandler`, and `PrintCrashIRInstrumentation` register concrete PIC callbacks. `StandardInstrumentations` aggregates them.
- Dependencies: uses `PassInstrumentationCallbacks`, IR/CGSCC/Loop/MIR types, verifier infrastructure, structural hashing, graph writer, signal handling, filesystem/process APIs, and system `dot` for CFG diff PDFs.
- Integration role: this is the observability and safety layer around pass execution. It does not schedule passes, but it can print, block, verify, diff, or time almost every pass/analysis event once registered with PIC.
- Risks: instrumentation can be expensive, especially structural hashing, CFG diffing, verification, and file output. Several behaviors depend on correct before/after stack discipline. `PreservedCFGCheckerInstrumentation` can intentionally hard-fail if passes overstate preservation. Crash-printing relies on global static state.
- Study notes: start from `StandardInstrumentations::registerCallbacks`, then inspect each instrumentation class’s `registerCallbacks`. The generic `Any`-based IR unwrapping and filtering logic is foundational. The CFG checker is particularly important for understanding how LLVM enforces analysis-preservation contracts in debug builds.
