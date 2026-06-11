# Research: sources/llvm-project/clang/www/hacking.html

Source group: `group-006140-77b9998f63f5`
Grouped report: `Docs/researches/groups/group-006140-77b9998f63f5_research.md`

## `sources/llvm-project/clang/www/hacking.html`
- Purpose: developer-focused guide for coding standards, debugging, testing, patch creation, and IR-generation inspection.
- Important symbols/configuration: sections `#style`, `#docs`, `#debugging`, `#testing`, `#patches`, `#irgen`; explicit local rule that `cstdio` is forbidden in library code in favor of `llvm::errs()` / `raw_ostream`; testing guidance for `make check-clang`, `llvm-lit`, Visual Studio, and libc++-impacting changes.
- Dependencies: site CSS/menu; links to LLVM coding standards, doxygen, LangRef, lit docs, libc++ docs, natvis/LLDB formatter files.
- Integration role: operational guidance for contributing and validating changes, especially around regression testing and frontend/library expectations.
- Risks: some testing instructions still reference older `make test` flows alongside CMake/lit flows; contributors could follow outdated paths if not cross-checking build system reality.
- Study notes: this page captures policy-level expectations that matter to code review: clean output APIs, complete testing, debugger helpers, and awareness of downstream libc++ CI.
