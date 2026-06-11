# Research: sources/llvm-project/clang/lib/Sema/SemaX86.cpp

Source group: `group-004984-daff855ff9ce`
Grouped report: `Docs/researches/groups/group-004984-daff855ff9ce_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaX86.cpp`
Purpose: x86-specific semantic validation for builtin immediates, rounding/SAE controls, gather/scatter scales, AMX tile register operands, and a few x86 attributes.

- Important symbols/configuration:
  - `CheckBuiltinRoundingOrSAE` is a large builtin-ID classifier that identifies which argument encodes rounding/SAE and whether RC bits are allowed; it enforces the accepted immediate encodings.
  - `CheckBuiltinGatherScatterScale` validates gather/scatter scale immediates to `{1,2,4,8}`.
  - `CheckBuiltinTileArgumentsRange`, `CheckBuiltinTileDuplicate`, `CheckBuiltinTileRangeAndDuplicate`, `CheckBuiltinTileArguments` validate AMX tile register immediates in `[0,7]` and catch duplicates where required.
  - `isX86_32Builtin` and the early guard in `CheckBuiltinFunctionCall` reject 32-bit-only builtins on non-x86-32 targets.
  - `CheckBuiltinFunctionCall` is the main dispatcher: first target-wide special checks, then a very large immediate-range switch using `BuiltinConstantArgRange`.
  - `handleAnyInterruptAttr` enforces x86/x86_64 interrupt handler signatures: function prototype, `void` return, 1 or 2 args, first arg pointer, optional second arg exact-width unsigned integer.
  - `handleForceAlignArgPointerAttr` accepts only function-ish declarations and deliberately ignores function pointer cases without warning.
  - `checkTargetClonesAttr` parses/validates `target_clones` fragments, checks CPUs/features through `TargetInfo`, warns on duplicates/mixed syntax, and requires `default`.
- Dependencies:
  - Depends on `TargetBuiltins.h` builtin ID tables, `TargetInfo`/`Triple` for arch checks and feature validation, and generic Sema constant-argument helpers.
  - Uses `llvm::APSInt` for immediate extraction and `std::bitset` for AMX tile duplicate tracking.
- Integration role:
  - This file is the x86 semantic gatekeeper for builtin-call correctness before lowering to x86 intrinsics/instructions.
  - It also enforces frontend correctness for x86-specific attributes that later affect calling convention, code generation, and function multiversioning.
- Risks:
  - The builtin validation logic is heavily hardcoded by builtin ID and argument index; drift between builtin definitions and these switches is a maintenance hazard.
  - Large switch tables are easy to regress when adding new intrinsics or changing signatures.
  - Several checks intentionally warn-as-error rather than hard fail for out-of-range immediates, which preserves dead-code/template behavior but can hide mistakes if diagnostics policy changes.
  - `checkTargetClonesAttr` mixes parsing, validation, dedup detection, and mangling-affecting accumulation; subtle parsing changes can affect ABI-visible multiversion names.
- Study notes:
  - Read `CheckBuiltinFunctionCall` as the central control flow and treat the helper switches as data tables embedded in code.
  - The AMX tile checks and `target_clones` validation are the most structurally distinct logic; the rest is mostly immediate-policy enforcement for many builtin families.
