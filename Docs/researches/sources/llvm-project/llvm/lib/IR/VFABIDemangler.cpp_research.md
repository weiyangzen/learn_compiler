# Research: sources/llvm-project/llvm/lib/IR/VFABIDemangler.cpp

Source group: `group-006353-94cf3a968202`
Grouped report: `Docs/researches/groups/group-006353-94cf3a968202_research.md`

## `sources/llvm-project/llvm/lib/IR/VFABIDemangler.cpp`
Purpose: parses Vector Function ABI mangled names, validates them against scalar signatures, and constructs vector-function metadata/types.

Important symbols/configuration:
- Parser helpers: `tryParseISA`, `tryParseMask`, `tryParseVLEN`, `tryParseParameter`, `tryParseAlign`.
- `ParseRet`: tri-state parser result (`OK`, `None`, `Error`).
- ISA decoding supports LLVM internal, AdvancedSIMD, SVE, RVV, SSE/AVX/AVX2/AVX512.
- Linear/uniform/vector parameter decoding maps to `VFParamKind`.
- Scalable VF inference:
  - `getElementCountForTy`
  - `getScalableECFromSignature`
- Main entry: `VFABI::tryDemangleForVFABI`.
- Helpers:
  - `getVectorVariantNames`
  - `createFunctionType`
  - `setVectorVariantNames`
  - `VFShape::hasValidParameterList`

Dependencies:
- `VFABIDemangler.h` data types (`VFInfo`, `VFShape`, `VFParameter`, `VFISAKind`).
- `VectorTypeUtils` for return-type vectorization and struct handling.
- Module symbol lookup for validating redirections / variant existence.

Integration role:
- Converts ABI strings from call attributes into structured vectorization metadata.
- Used to discover vector variants attached to callsites and to synthesize vector function signatures.

Risks:
- Parsing is permissive in some ISA cases but strict on signature/parameter count alignment.
- Scalable vector support is limited to SVE/RVV and inferred heuristically from scalar element types.
- Redirection handling is subtle: for parenthesized custom vector names, `VectorName` is reassigned from the remaining substring after trimming.
- `VFShape::hasValidParameterList` allows global predicate anywhere, while earlier assertions in demangling require it last after masked augmentation; consumers should respect the stricter construction path.

Study notes:
- The parser is token-based and incremental; read it in mangling order `_ZGV<isa><mask><vlen><params>_<scalar>(redir?)`.
- The interesting semantic work is not parsing but validating scalable VF from signature element widths.
