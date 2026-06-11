# Research: sources/llvm-project/llvm/lib/IR/InlineAsm.cpp

Source group: `group-006349-846b3683606c`
Grouped report: `Docs/researches/groups/group-006349-846b3683606c_research.md`

## `sources/llvm-project/llvm/lib/IR/InlineAsm.cpp`
- Purpose: implements uniqued `InlineAsm` constants, assembly-string splitting, constraint parsing, and signature/constraint verification.
- Important symbols: `InlineAsm::get` interns by `(asm, constraints, function type, flags)` in `LLVMContextImpl`; `ConstraintInfo::Parse` handles outputs/inputs/clobbers/labels, early-clobber, commutative, indirect, matching operands, and multi-alternative constraints; `verify` checks type/constraint consistency.
- Dependencies/integration: depends on context constant uniquing, `FunctionType`, and string parsing utilities; verification returns `llvm::Error` with `invalid_argument`.
- Risks: constraint parsing is intentionally strict and rejects unsupported modifiers (`#`, `*` register preference), malformed register refs, bad matching constraints, and output/input ordering violations; labels are counted here but fully validated elsewhere.
- Study notes: this file defines LLVM’s accepted inline-asm constraint grammar; `ParseConstraints` plus `verify` are the key entry points for frontends and IR readers.
