# Research: sources/llvm-project/llvm/include/llvm/IR/PatternMatch.h

Source group: `group-006217-cf55b0af0d9f`
Grouped report: `Docs/researches/groups/group-006217-cf55b0af0d9f_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/PatternMatch.h`

Purpose: header-only matcher DSL for LLVM IR trees. It gives optimizers and analyses a concise way to recognize IR idioms, bind operands, and normalize multiple spellings of the same semantics.

Important symbols/configuration:
- Core entry points are `match(V, P)` and `match_fn(P)`.
- Matcher families cover value kinds (`m_Value`, `m_Constant`, `m_Instruction`), constants/predicates (`m_APInt`, `m_Zero`, `m_Power2`, `m_NaN`), opcode-specific nodes (`m_Add`, `m_FNeg`, `m_ICmp`, `m_Select`, `m_GEP`), casts (`m_ZExt`, `m_SExtLike`, `m_PtrToIntSameSize`), control flow (`m_Br`, `m_UnconditionalBr`), intrinsics (`m_Intrinsic`, `m_FAbs`, `m_Ctlz`), and higher-level idioms (`m_SMax`, `m_LogicalAnd`, `m_UAddWithOverflow`, `m_SelectLike`, `m_Signum`).
- Commutative variants (`m_c_*`) preserve stable evaluation order while retrying swapped operands.
- Fast-math and nowrap/exact filters are explicit wrappers such as `m_AllowReassoc`, `m_Exact`, `m_NSWAdd`, `m_NUWTrunc`.
- Vector/splat handling is built into many constant matchers, often with poison-policy variants like `AllowPoison`/`ForbidPoison`.

Dependencies:
- Heavy use of LLVM IR class hierarchy: `Value`, `Instruction`, `Constant*`, `CmpInst`, `IntrinsicInst`, `Operator`, `DataLayout`, `FastMathFlags`.
- Relies on helper combinators from `llvm/Support/PatternMatchHelpers.h` and RTTI utilities like `dyn_cast`, `isa`, `cast`.

Integration role:
- This is a foundational utility for InstCombine-like canonicalization, peephole transforms, and IR analyses that need structural pattern recognition without manual opcode/type ladders.
- Because it is templated and inline, it is designed for pervasive inclusion and zero/low overhead matching in hot optimization code.

Risks:
- Semantic matching is intentionally broader than textual equivalence: e.g. `m_FNeg` also accepts `fsub -0.0, X`; `m_SelectLike` accepts `zext/sext` forms; logical matchers accept select-based poison-blocking forms. Transforms must understand the semantic, not just syntactic, contract.
- Poison/undef policy differs across helpers. Several matchers explicitly allow poison in vector splats; using the wrong variant can change legality.
- Some helpers only support fixed vectors or constants and say so in comments; scalable-vector and non-constant splat cases are often excluded.
- Stable evaluation order matters when binding values; `m_Specific(X)` vs `m_Deferred(X)` is an easy footgun.

Study notes:
- Read this as a taxonomy: primitive binders/combinators first, then constants, operators, idiom recognizers.
- Pay attention to comments documenting semantic equivalences and poison behavior; they are part of the API.
- For LLVM pass research, focus on idiom-level helpers (`m_MaxOrMin`, `m_UAddWithOverflow`, `m_LogicalOp`, intrinsic matchers), since these are the ones most likely to drive transforms.
