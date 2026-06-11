# Research: sources/llvm-project/clang/lib/CIR/Dialect/Transforms/TargetLowering/CIRCXXABI.h

Source group: `group-004869-351d0234c790`
Grouped report: `Docs/researches/groups/group-004869-351d0234c790_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/TargetLowering/CIRCXXABI.h`
- Purpose: abstract interface for CIR C++ ABI lowering, mirroring the role of Clang CodeGen’s C++ ABI layer but expressed in CIR terms.
- Important symbols/configuration: virtual APIs cover lowering of member/data pointer types and constants, runtime-member access, method lookup, base/derived casts, comparisons, bitcasts/bool casts, `dynamic_cast`, vtable typeinfo lookup, and array-cookie logic; factory `createItaniumCXXABI`.
- Dependencies/integration: owned by `LowerModule`; consumed by later target/C++ ABI lowering passes to turn high-level CIR ABI-sensitive ops into ABI-concrete CIR sequences.
- Risks: large surface area means many ABI-sensitive semantics live behind virtual contracts; unsupported ABIs must provide full implementations or lowering will be incomplete.
- Study notes: this is the main abstraction boundary between generic CIR lowering and ABI-family-specific details.
