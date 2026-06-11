# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx11-thread-local.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-thread-local.cpp`
Comprehensive TLS codegen test for globals, statics, class/template members, local statics, guards, wrappers, explicit instantiations, anonymous-namespace TLS, and destructor registration through platform-specific APIs. Key symbols include `a/b/c/d`, `U::m`, templates `V/W/X`, `tls_dtor()`, `__tls_init`, many `_ZTH/_ZTW` wrappers, and platform-specific atexit hooks; this is one of the most ABI-sensitive files in the group, with initialization ordering, wrapper omission, or destructor registration errors the main risks.
