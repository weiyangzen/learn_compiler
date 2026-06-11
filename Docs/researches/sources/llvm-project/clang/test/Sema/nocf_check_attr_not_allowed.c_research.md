# Research: sources/llvm-project/clang/test/Sema/nocf_check_attr_not_allowed.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/nocf_check_attr_not_allowed.c`
- Purpose: ensures `nocf_check` is ignored or rejected appropriately when CF protection is absent or unsupported for the target.
- Key config: PowerPC and ARM triples, with and without `-fcf-protection=branch`.
- Integration/risk/study: attribute is both target- and option-dependent; regex-based expectation allows either “unknown attribute” or “ignored; use -fcf-protection”.
