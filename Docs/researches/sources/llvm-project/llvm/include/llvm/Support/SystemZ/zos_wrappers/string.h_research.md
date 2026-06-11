# Research: sources/llvm-project/llvm/include/llvm/Support/SystemZ/zos_wrappers/string.h

Source group: `group-006237-26f7f8304494`
Grouped report: `Docs/researches/groups/group-006237-26f7f8304494_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/SystemZ/zos_wrappers/string.h`
Purpose: z/OS wrapper header that injects missing libc-style string APIs. Important declarations are `strsignal` and `strnlen`, both remapped with `asm("llvm_zos_*")` symbol names. Dependency is `#include_next <string.h>` plus C linkage guards. Integration role: portability shim so LLVM code can call common APIs uniformly on z/OS USS. Risks/study notes: ABI is sensitive because symbol names are forced; only declarations are here, so platform-specific implementation correctness lives elsewhere.
