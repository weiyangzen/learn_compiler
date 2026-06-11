# Research: sources/llvm-project/clang/lib/Support/RISCVVIntrinsicUtils.cpp

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/Support/RISCVVIntrinsicUtils.cpp`
Purpose: implements RISC-V vector intrinsic type/prototype parsing, validation, caching, builtin-name generation, and intrinsic metadata assembly. Important symbols: `LMULType`, `RVVType`, `PrototypeDescriptor::parsePrototypeDescriptor`, `RVVTypeCache::{computeType,computeTypes}`, `RVVIntrinsic` constructors/helpers, and `parsePrototypes`; it derives C/Clang builtin strings, short suffixes, tuple/mask behavior, policy suffixes, and legality. Dependencies/integration: used by Clang’s RVV intrinsic generation/support layers; depends on LLVM string utilities, raw_ostreams, and enums/types declared in the corresponding header. Risks/study notes: correctness hinges on dense modifier encodings and many `llvm_unreachable` assertions. Prototype parsing supports complex modifiers like `Log2EEW`, fixed SEW/LMUL, tuples, immediate/pointer/const overrides, and policy-driven masked/passthru operand insertion; this file is effectively ABI/builtin-signature logic, so small bugs can cascade into emitted intrinsic declarations.
