# Research: sources/llvm-project/llvm/include/llvm/XRay/FDRLogBuilder.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/XRay/FDRLogBuilder.h`
- Purpose: small utility for constructing in-memory sequences of FDR records for tests or ad hoc generation.
- Important symbols: `LogBuilder`, templated `add<R>(...)`, `consume`.
- Dependencies/config: owns `std::vector<std::unique_ptr<Record>>`.
- Integration role: ergonomic test fixture builder for XRay FDR pipelines.
- Risks: no validation is performed; callers can build nonsensical record sequences.
- Study notes: fluent API supports chaining and mirrors examples in comments.
