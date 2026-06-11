# Research: sources/llvm-project/clang/lib/CodeGen/CGCXXABI.cpp

Source group: `group-004873-7a038261d121`
Grouped report: `Docs/researches/groups/group-004873-7a038261d121_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGCXXABI.cpp`
Purpose: default/base implementations for ABI hooks in `CGCXXABI`, including many conservative fallbacks and unsupported-feature diagnostics.

Important symbols/configuration:
- Unsupported-member-pointer path:
  - `GetBogusMemberPointer`
  - `ConvertMemberPointerType`
  - `EmitLoadOfMemberFunctionPointer`
  - `EmitMemberDataPointerAddress`
  - conversion/comparison/null-test helpers
  These mostly diagnose and return null/false placeholders.
- `buildThisParam`, `loadIncomingCXXThis`, `setCXXABIThisValue`: common setup for implicit `this`.
- `mayNeedDestruction` / `isEmittedWithConstantInitializer`: important policy helpers for static/thread-local initialization decisions.
- Array-cookie defaults:
  - `GetArrayCookieSize`, `getArrayCookieSizeImpl`
  - `InitializeArrayCookie`
  - `ReadArrayCookie`, `readArrayCookieImpl`
  Base implementation largely says “unsupported” or zero-sized unless derived ABIs override.
- Destructor/linkage defaults:
  - `setCXXDestructorDLLStorage`
  - `getCXXDestructorLinkage`
  - `NeedsVTTParameter`
- `addImplicitConstructorArgs`: inserts ABI-provided prefix/suffix constructor call args.

Dependencies:
- Uses `CodeGenFunction`, diagnostics, AST type queries, linkage computation from `CodeGenModule`.

Integration role:
- Provides shared non-virtual utility and default behavior for concrete Itanium/MS ABIs.
- Encapsulates common decisions about `this` alignment, constant initialization, and cookie handling.

Risks:
- Many methods return placeholder values after diagnosing unsupported ABI features; callers must not assume semantic support from the base class.
- Constant-initializer logic depends on linkage/weak-definition subtleties and affects thread wrapper generation.
- Array-cookie defaults are intentionally nonfunctional; missing overrides in a derived ABI would be a serious bug.

Study notes:
- Good file for understanding what every concrete ABI must override.
- The `isEmittedWithConstantInitializer` helper is a policy hotspot for TLS and global initialization codegen.
