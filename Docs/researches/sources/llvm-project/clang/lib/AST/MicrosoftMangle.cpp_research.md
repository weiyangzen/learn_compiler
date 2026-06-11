# Research: sources/llvm-project/clang/lib/AST/MicrosoftMangle.cpp

Source group: `group-004834-c0c51d0b7b18`
Grouped report: `Docs/researches/groups/group-004834-c0c51d0b7b18_research.md`

## `sources/llvm-project/clang/lib/AST/MicrosoftMangle.cpp`
Purpose: implements Clang’s Microsoft Visual C++ ABI name mangling for declarations, types, RTTI artifacts, thunks, string literals, and various ABI-only helper symbols. It is the core AST-side encoder used when targeting the MS ABI.

Important symbols/configuration:
- `MicrosoftMangleContextImpl` extends `MicrosoftMangleContext` and owns numbering/state for discriminators, lambdas, SEH blocks, anonymous namespace hashing, and public entrypoints like `mangleCXXName`, `mangleThunk`, `mangleCXXVFTable`, `mangleStringLiteral`.
- `MicrosoftCXXNameMangler` performs per-symbol encoding. Key state includes name/type backreference tables, template-arg memoization, `Structor`/`StructorType` for ctor/dtor variants, and `PointersAre64Bit`.
- `msvc_hashing_ostream` enforces MSVC-like long-name handling: names under 4096 bytes pass through; longer names are replaced with `??@<md5>@`, preserving leading `\01`.
- ABI behavior is gated by language/target settings from `ASTContext` / `LangOptions`, especially `isCompatibleWithMSVC(...)`, pointer width, ObjC mode, C++17 noexcept mangling, HLSL, address spaces, `RegCall4`, CUDA/OpenCL kernel attrs.

Dependencies:
- Heavy AST coupling: `Decl`, `Type`, `TemplateArgument`, `APValue`, `GlobalDecl`, `VTableBuilder`, `CXXInheritance`, `ASTRecordLayout`.
- Uses `MicrosoftVTableContext` for virtual member pointer thunk location data.
- Uses diagnostics (`diag::err_ms_mangle_unsupported*`) instead of silently inventing manglings for many unsupported dependent/extension cases.
- Uses LLVM support utilities: `MD5`, `JamCRC`, `xxh3_64bits`, `StringSaver`, `APSInt`, `APFloat`.

Integration role:
- Called by CodeGen / ABI lowering whenever a symbol name, RTTI name, vf/vbtable symbol, guard variable, SEH helper, or string literal name must match MS ABI rules.
- Encodes many Clang-only extensions into artificial `__clang`/synthetic tag types so they remain linkable even when MSVC has no native encoding.
- Handles subtle source-sensitive mangling decisions: first declaration vs canonical type, default-argument lambdas, block literals, extern `"C"` overloadability, anonymous namespaces, and template NTTP structural values.

Risks:
- Behavior is intentionally non-canonical in many places because MSVC mangles “as written”; refactors that canonicalize more aggressively can silently break ABI compatibility.
- Many unsupported type/value forms only emit diagnostics (`decltype`, dependent vectors/matrices, some template expressions, fixed-point/matrix APValues); these are extension pressure points.
- Template structural value mangling contains compatibility quirks and admitted collision risk, especially array-to-pointer decay and MSVC bug emulation.
- Long-name hashing and anonymous-namespace hashing are Clang-defined, not MSVC-derived; compatibility is intentionally internal-only there.

Study notes:
- Start from `mangleCXXName` -> `MicrosoftCXXNameMangler::mangle` -> `mangleName` / `mangleFunctionEncoding` / `mangleVariableEncoding`.
- `mangleType` plus the overload set is the main dispatch tree; `QualifierMangleMode` controls whether qualifiers are emitted, escaped, or treated as result-type syntax.
- Template argument support is extensive and worth reading separately: `mangleTemplateArg` and `mangleTemplateArgValue`.
- ABI-special symbol builders near the end of the file are a good map of non-user-facing MS ABI artifacts: thunks, RTTI, catchable types, guard vars, init/fini stubs, string literals.
