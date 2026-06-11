# Research: sources/llvm-project/clang/include/clang/Sema/TypoCorrection.h

Source group: `group-004812-6b312b24d08c`
Grouped report: `Docs/researches/groups/group-004812-6b312b24d08c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/TypoCorrection.h`
Encapsulates typo-correction candidates plus filtering/ranking callbacks. `TypoCorrection` stores the corrected `DeclarationName`, optional qualifier (`NestedNameSpecifier`), candidate decl set, weighted edit-distance components, replacement range, import requirement, and extra diagnostics; the weighting constants (`CharDistanceWeight`, `QualifierDistanceWeight`, `CallbackDistanceWeight`) and `NormalizeEditDistance` define ranking behavior, and keywords are represented by a `nullptr` sentinel in `CorrectionDecls`. The callback hierarchy (`CorrectionCandidateCallback`, `QualifiedLookupValidatorCCC`, `DefaultFilterCCC`, `DeclFilterCCC`, `FunctionCallFilterCCC`, `NoTypoCorrectionCCC`) plugs policy into `Sema::CorrectTypo`; risk points are the sentinel-based keyword encoding, module-import-sensitive resolution, and callback clone/lifetime requirements. Study note: this file separates candidate data from admissibility/ranking policy cleanly, which is useful when tracing typo diagnostics.
