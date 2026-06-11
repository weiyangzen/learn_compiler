# Research: sources/llvm-project/clang/include/clang/Sema/TemplateDeduction.h

Source group: `group-004812-6b312b24d08c`
Grouped report: `Docs/researches/groups/group-004812-6b312b24d08c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/TemplateDeduction.h`
Holds the sema-side bookkeeping for template argument deduction success/failure and candidate reporting. `sema::TemplateDeductionInfo` stores deduced sugared/canonical argument lists, SFINAE-suppressed diagnostics, explicit-arg counts, failure metadata (`Param`, `FirstArg`, `SecondArg`, `CallArgIndex`), pending deduced packs, and constraint-satisfaction results; `DeductionFailureInfo` is the compact persisted failure container; `TemplateSpecCandidate` and `TemplateSpecCandidateSet` generalize overload-style diagnostics for template specializations. Dependencies include `SemaConcept.h`, `ASTConcept.h`, `DeclTemplate.h`, `TemplateBase.h`, `PartialDiagnostic`, and `Ownership.h`; integration is directly on the hot path of overload resolution, specialization matching, and diagnostic emission. Risks are manual ownership/lifetime (`takeSugared`, `takeCanonical`, `Destroy`), subtle SFINAE diagnostic suppression rules, and compact bitfield/opaque `void *Data` storage.
