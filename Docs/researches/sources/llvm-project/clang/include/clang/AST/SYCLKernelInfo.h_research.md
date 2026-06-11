# Research: sources/llvm-project/clang/include/clang/AST/SYCLKernelInfo.h

Source group: `group-004774-f7e56e24cdc0`
Grouped report: `Docs/researches/groups/group-004774-f7e56e24cdc0_research.md`

## `sources/llvm-project/clang/include/clang/AST/SYCLKernelInfo.h`
- Purpose: tiny value object carrying AST-visible metadata for a SYCL kernel.
- Important symbols:
  - `SYCLKernelInfo(CanQualType, const FunctionDecl *, const std::string &)`.
  - Accessors `getKernelNameType`, `getKernelEntryPointDecl`, `GetKernelName`.
- Stored state: canonical kernel-name type, entry-point function decl pointer, and a copied kernel name string.
- Dependencies: `CanonicalType.h`, `Decl.h`, `Type.h`; relies on AST-owned `FunctionDecl` lifetime.
- Integration role: a handoff container between AST/sema logic that identifies kernels and later consumers that need stable kernel metadata.
- Risks:
  - The API is intentionally thin; no nullability or consistency checks are enforced here.
  - `GetKernelName` uses non-LLVM naming style, so grep-based navigation should include both `getKernel...` and `GetKernelName`.
