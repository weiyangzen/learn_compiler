# Research: sources/llvm-project/clang/test/Driver/nodefaultlib.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/nodefaultlib.c`
- Purpose: verifies `-nodefaultlibs` suppresses default runtime/C/C++ libraries while retaining crt objects.
- Important configuration: Linux C link should keep `crtbegin/crtend` but drop `-lgcc`, `-lc`; C++ case with `-nostdlib++` ensures user `-lstdc++` is preserved and not rewritten to default stdlib.
- Dependencies/integration: linker line construction.
- Risks/study notes: good distinction between startup objects and default libraries.
