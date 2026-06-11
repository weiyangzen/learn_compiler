# Research: sources/llvm-project/clang/test/CodeGenCXX/dllstorage-visibility.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllstorage-visibility.cpp`

- Purpose: verifies that `dllimport`/`dllexport` imply non-hidden linkage intent and interact correctly with ELF-style visibility attributes on Windows targets.
- Important symbols/config: macros `HIDDEN`, `PROTECTED`, `DEFAULT`; `ERR1/ERR2/ERR3` modes check diagnostics forbidding hidden/protected visibility on `dllimport` and hidden visibility on `dllexport`.
- Dependencies/integration: covers attribute merging between storage-class DLL attributes and visibility controls, including inline methods, namespace/class members, and `#pragma GCC visibility`.
- Risks/study notes: the test distinguishes “IR visibility on definitions” from “semantic validity of declarations”; the GNU path still uses Windows DLL storage classes, so it is checking mixed-model behavior rather than pure ELF rules.
