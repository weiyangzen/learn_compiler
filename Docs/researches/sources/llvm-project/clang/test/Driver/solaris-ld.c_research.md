# Research: sources/llvm-project/clang/test/Driver/solaris-ld.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/solaris-ld.c`
Purpose: broad Solaris linker invocation test across SPARC/x86, 32/64-bit, native `ld` vs `gld`, PIE/shared/static/relocatable modes, runtime libraries, `crt*.o`, `values-*.o`, and `crtfastmath.o`. Important configs include `-rtlib=platform`, `--unwindlib=platform`, `-static-libgcc`, `-ffast-math`, and the Solaris-specific `-z type=pie` vs GNU `-pie`; integration role is end-to-end Solaris linker job construction. Risk: very string-order sensitive, but it protects a large amount of non-default platform policy.
