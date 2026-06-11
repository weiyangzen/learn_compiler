# Research: sources/llvm-project/llvm/lib/Support/rpmalloc/rpnew.h

Source group: `group-006395-d9a58b18f17a`
Grouped report: `Docs/researches/groups/group-006395-d9a58b18f17a_research.md`

## `sources/llvm-project/llvm/lib/Support/rpmalloc/rpnew.h`
- Purpose: C++ operator `new`/`delete` shim redirecting global allocation to `rpmalloc`/`rpfree`, including aligned and sized forms when the language mode supports them.
- Important symbols: overrides for scalar/array `operator new`, `operator delete`, nothrow variants, C++14 sized delete, and C++17 aligned new/delete using `rpaligned_alloc`.
- Dependencies: includes `<new>` and `rpmalloc.h`; guarded by `#ifdef __cplusplus`.
- Integration role: this is the bridge used when consumers want C++ global allocation to ride on the rpmalloc backend instead of just calling the C API directly.
- Risks/study notes: definitions are in the header and marked `extern`, so inclusion strategy matters to avoid multiple-definition/linkage surprises. Aligned new relies on rpmalloc’s stricter alignment caveat from `rpmalloc.h`.
