# Research: sources/llvm-project/llvm/lib/Support/rpmalloc/malloc.c

Source group: `group-006394-1ade942e6c30`
Grouped report: `Docs/researches/groups/group-006394-1ade942e6c30_research.md`

## `sources/llvm-project/llvm/lib/Support/rpmalloc/malloc.c`
- Purpose: override layer for `rpmalloc`, exposing libc allocation APIs and C++ `new`/`delete` ABI symbols, plus preload-style process/thread initialization hooks.
- Important symbols/config: platform-selection macros (`ARCH_64BIT`, `USE_IMPLEMENT`, `USE_INTERPOSE`, `USE_ALIAS`, `ENABLE_OVERRIDE`, `ENABLE_PRELOAD`) control whether functions are emitted directly, interposed on Apple, or aliased on ELF-like systems; many Itanium ABI mangled symbols (`_Znwm`, `_ZdlPv`, etc.) are exported explicitly.
- Dependencies/integration: forwards to allocator primitives such as `rpmalloc`, `rpcalloc`, `rprealloc`, `rpfree`, `rpaligned_alloc`, and thread lifecycle helpers; integrates with `pthread_create`, constructors/destructors, and glibc `__libc_*` entrypoints when enabled.
- Risks/study notes: this file is highly ABI- and platform-sensitive; visible code shows suspicious signature/identifier issues in the 32-bit C++ delete branch (`align`/`a` mismatches) and a likely bad interpose pair mapping `calloc` to `rpmalloc` rather than `rpcalloc`; preload/thread interception paths depend on dynamic linker behavior (`dlsym`, `RTLD_NEXT`, Mach interpose sections), so this file is the highest binary-tooling risk in the manifest.
