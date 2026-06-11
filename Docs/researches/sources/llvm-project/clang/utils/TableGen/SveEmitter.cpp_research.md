# Research: sources/llvm-project/clang/utils/TableGen/SveEmitter.cpp

Source group: `group-006136-80b24c39da24`
Grouped report: `Docs/researches/groups/group-006136-80b24c39da24_research.md`

## `sources/llvm-project/clang/utils/TableGen/SveEmitter.cpp`
Purpose: Clang TableGen backend for ARM SVE/SME ACLE generation. It turns `Inst` records plus enum-like TableGen defs (`EltType`, `FlagType`, `MergeType`, `ImmCheckType`, etc.) into headers (`arm_sve.h`, `arm_sme.h`), builtin tables, LLVM intrinsic maps, range-check tables, JSON manifests, and streaming/ZA state metadata.

Important symbols/configuration:
- `SVEType` is the core type decoder. `applyTypespec()` interprets compact type-spec strings; `applyModifier()` mutates scalar/vector/pointer/immediate shape; `builtin_str()` emits Clang builtin encodings; `str()` emits C-facing typedef names.
- `Intrinsic` models one instantiated builtin variant. It handles overload mangling (`ClassS` vs `ClassG`), template replacement in names (`{d}`, `{0}`...), guard formatting, FPMR tagging, splat detection, and declaration emission.
- `SVEEmitter` owns TableGen record lookups, flag encoding, and all output modes. `Reinterprets` hardcodes the cross-product source/target reinterpret families.

Dependencies/integration:
- Reads only TableGen `RecordKeeper` data; depends on LLVM TableGen utilities, `AArch64ImmCheck.h`, `StringToOffsetTable`, and Clang consumers that include generated `.inc`/`.json`/headers.
- `createBuiltins*`, `createCodeGenMap`, `createRangeChecks`, `createStreamingAttrs`, and `createBuiltinZAState` feed Clang Sema/CodeGen builtin dispatch.
- `EmitSve*`/`EmitSme*` functions are the backend entrypoints called from `TableGen.cpp`.

Risks:
- The type/prototype encoding is dense and brittle; adding new modifier chars requires coordinated changes across `applyModifier`, `getProtoModifier`, splat handling, mangling, and range-check logic.
- `SetsFPMR` is assigned per loop iteration in `Intrinsic` construction rather than ORed, so only the last parsed type controls the final `_fpm` suffix/flag.
- Several paths rely on `llvm_unreachable`/`assert`, so malformed TableGen records fail hard rather than degrading gracefully.
- `createBuiltinsJSON()` is reused for SME too; that is intentional here, but any future divergence between SVE/SME JSON formats must be handled explicitly.

Study notes:
- Read this together with `arm_sve.td`/`arm_sme.td` to understand the prototype mini-language.
- The generated JSON is directly consumed by `aarch64_builtins_test_generator.py`, so the `"builtin"` string format and imm-check pseudo-types are part of a cross-tool contract.
