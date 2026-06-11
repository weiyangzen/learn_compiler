# Research: sources/llvm-project/llvm/include/llvm/IR/PrintPasses.h

Source group: `group-006217-cf55b0af0d9f`
Grouped report: `Docs/researches/groups/group-006217-cf55b0af0d9f_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/PrintPasses.h`

Purpose: declarations for LLVM’s IR-printing control layer around pass execution.

Important symbols/configuration:
- `enum class ChangePrinter` encodes printing/diff modes: none, verbose/quiet text, diff variants, and CFG dot output variants.
- Global CLI configuration entry is `extern cl::opt<ChangePrinter> PrintChanged`.
- Query APIs split between coarse and fine-grained checks: `shouldPrintBeforeSomePass`, `shouldPrintBeforePass`, `shouldPrintBeforeAll`, and matching `After*` variants.
- Filtering/introspection helpers: `printBeforePasses`, `printAfterPasses`, `isPassInPrintList`, `isFilterPassesEmpty`, `isFunctionInPrintList`.
- File/diff utilities: `prepareTempFiles`, `cleanUpTempFiles`, `doSystemDiff`.

Dependencies:
- Command-line support via `llvm/Support/CommandLine.h`.
- String APIs via `StringRef`; temp-file helpers use `SmallVector`, `ArrayRef`, `std::error_code`.

Integration role:
- Central interface used by pass managers or print instrumentation to decide when and how to emit IR snapshots.
- `doSystemDiff` indicates integration with external diff tooling rather than a purely in-process diff engine.

Risks:
- This header is declaration-only; actual policy and CLI semantics live elsewhere.
- External diff/temp-file workflow implies platform/tooling sensitivity and failure modes expressed via `std::error_code` or returned strings.
- Pass names are string-based (`PassID`/`PassName`), so correctness depends on naming consistency.

Study notes:
- Treat this as the public contract for print instrumentation rather than the implementation.
- The interesting split is between pass filtering, function filtering, and change presentation mode.
