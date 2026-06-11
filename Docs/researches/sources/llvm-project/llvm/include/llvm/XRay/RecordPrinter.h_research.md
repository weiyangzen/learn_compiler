# Research: sources/llvm-project/llvm/include/llvm/XRay/RecordPrinter.h

Source group: `group-006249-48c7769b0371`
Grouped report: `Docs/researches/groups/group-006249-48c7769b0371_research.md`

## `sources/llvm-project/llvm/include/llvm/XRay/RecordPrinter.h`
`RecordPrinter` is a `RecordVisitor` implementation for formatting FDR trace records into human-readable output. Its only state is the destination `raw_ostream` and an optional delimiter string, while the public surface is the set of `visit(...)` overrides for all supported FDR record variants. Dependencies are `raw_ostream`, `Error`, and `llvm/XRay/FDRRecords.h`; integration role is presentation/debug tooling, not trace storage. Risks/study notes: formatting policy lives entirely in out-of-line visit methods, so compatibility with new record versions depends on keeping this visitor updated.
