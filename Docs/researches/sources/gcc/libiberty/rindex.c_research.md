# Research: sources/gcc/libiberty/rindex.c

## Purpose
This file supplies an obsolete BSD-style `rindex` entry point as a compatibility wrapper. Its only job is to preserve callers that still use `rindex` while directing the actual work to `strrchr` ([rindex.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rindex.c:1), [rindex.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rindex.c:5)).

## Important APIs/Data Structures
The only API is `char *rindex (const char *s, int c)`, and there are no local data structures or global variables. The file declares `extern char *strrchr (const char *, int);` and immediately forwards to it ([rindex.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rindex.c:15), [rindex.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rindex.c:18)).

## Control Flow
Control flow is trivial: `rindex` receives the string and character, calls `strrchr(s, c)`, and returns the result unchanged ([rindex.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rindex.c:18), [rindex.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rindex.c:20)). All search behavior, null handling, and pointer semantics are inherited from the host `strrchr`.

## Dependencies
The implementation depends on the C library providing `strrchr`. It does not include `<string.h>` locally, instead declaring the symbol directly, which keeps the source minimal but pushes type/prototype correctness onto the surrounding build environment ([rindex.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rindex.c:15)).

## Integration Points
This file exists as a source-level compatibility point for older code that expects `rindex` to exist. In libiberty builds, it lets consumers link legacy BSD naming against a standard C implementation without carrying a second string-search routine ([rindex.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rindex.c:1), [rindex.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rindex.c:8)).

## Risks
The implementation is low risk because it defers entirely to `strrchr`, but it does preserve a deprecated interface and returns a non-const `char *` from a `const char *` input, matching old C conventions rather than modern const-correctness ([rindex.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rindex.c:5), [rindex.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rindex.c:17)). The direct `extern` declaration instead of a standard header could also become a portability issue on systems with unusual prototypes or stricter warnings ([rindex.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rindex.c:15)).

## Test/Build Signals
This file contains no dedicated tests or build metadata. The embedded documentation describes expected behavior and deprecation status, and the single-line wrapper makes verification straightforward: if `strrchr` is correct and linkable, `rindex` will behave the same way ([rindex.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rindex.c:7), [rindex.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rindex.c:20)).
