# Research: sources/llvm-project/llvm/include/llvm/Transforms/ObjCARC.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/ObjCARC.h`
Purpose: legacy/new-PM pass declarations for ObjC ARC scalar transforms. Key symbols: legacy factory `createObjCARCContractPass`, new-PM passes `ObjCARCOptPass`, `ObjCARCContractPass`, `ObjCARCExpandPass`, `PAEvalPass`. Dependencies: function PM plus legacy `Pass`. Integration: mixed compatibility layer between legacy and new PM for ARC cleanup/expansion/evaluation. Risks/study notes: `ObjCARCExpandPass` takes `Function &M` in `run`, likely a naming typo only; this header is interface glue across pass-manager eras.
