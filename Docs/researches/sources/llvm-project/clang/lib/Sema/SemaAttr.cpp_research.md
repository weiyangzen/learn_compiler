# Research: sources/llvm-project/clang/lib/Sema/SemaAttr.cpp

Source group: `group-004964-6f0e39f4ac0e`
Grouped report: `Docs/researches/groups/group-004964-6f0e39f4ac0e_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaAttr.cpp`
Purpose: semantic handling for non-trivial attributes and pragma-driven declaration state. This file applies implicit attributes from pragmas, manages pragma stacks, validates pragma attribute matchers, and performs several attribute inference passes for GSL/lifetime/nullability-related annotations.

Important symbols/configuration:
- `PragmaStackSentinelRAII` brackets per-scope pragma stack state for vtor disp, data/code sections, strict GS, etc.
- `AddAlignmentAttributesForRecord`, `AddMsStructLayoutForRecord` convert active `#pragma pack`, `#pragma options align`, `#pragma ms_struct`, `vtordisp` state into implicit record attributes.
- `inferGslPointerAttribute`, `inferGslOwnerPointerAttribute`, `inferLifetimeBoundAttribute`, `inferLifetimeCaptureByAttribute`, `inferNullableClassAttribute` implement std-library-specific annotation inference.
- Pragma handlers cover alignment/packing, section placement, floating-point behavior, MS pragmas (`comment`, `detect_mismatch`, `alloc_text`, `optimize`, `function`, `init_seg`, segment stacks), visibility stacks, and `#pragma clang attribute`.
- `ConstantFoldAttrArgs` eagerly folds attribute arguments into `ConstantExpr`.
- `ActOnPragmaAttributeAttribute` validates subject-matcher sets, including contradiction detection between parent/sub-rules and negated sub-rules.
- `checkCommonAttributeFeatures` is a reusable front-end filter for attribute language support, subject applicability, mutual exclusion, target support, and arg counts.

Dependencies:
- Uses `ASTConsumer` for top-level pragma-generated decl injection.
- Strong ties to `LangOptions`, `TargetInfo`, `Preprocessor`, lexer token utilities, attribute metadata tables (`AttrSubMatchRulesList.inc`), and many AST attribute classes.
- Lifetime inference depends on `clang/Analysis/Analyses/LifetimeSafety/LifetimeAnnotations.h`.

Integration role:
- Acts as the main semantic bridge from pragmas and attribute syntax to AST attributes and current-semantic-state stacks.
- Injects implicit attributes that later influence layout, codegen, warnings, and analyses.
- The std-library inference helpers enrich APIs without requiring explicit source annotations.

Risks:
- This file mixes many unrelated concerns; local changes can have broad semantic fallout.
- Several behaviors are target- or pragma-dialect-specific (`XLPragmaPack`, Microsoft ABI, Apple/visibility behavior), increasing configuration complexity.
- Attribute inference for standard-library names is heuristic and name-based; it must stay aligned with library conventions.
- Pragma stack mismatch handling and include-delayed diagnostics are stateful and easy to regress.

Study notes:
- Separate “stateful pragma stack management” from “attribute inference” when reading.
- The `#pragma clang attribute` matcher logic is worth studying independently; it performs nontrivial rule normalization and fix-it production.
- Watch for places where the file only records semantic state now and actual AST attribute attachment happens later (`AddPragmaAttributes`, `AddRangeBasedOptnone`, `AddSectionMSAllocText`).
