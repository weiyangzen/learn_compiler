# Research: sources/llvm-project/llvm/cmake/modules/UseLibtool.cmake

Source group: `group-006143-fb7452915471`
Grouped report: `Docs/researches/groups/group-006143-fb7452915471_research.md`

## `sources/llvm-project/llvm/cmake/modules/UseLibtool.cmake`
Purpose: override static library creation on Apple-like systems to use `libtool` instead of default archiver rules. Important configuration: discovers `CMAKE_LIBTOOL`, computes `LIBTOOL_NO_WARNING_FLAG` from cctools version, rewrites `CMAKE_<LANG>_CREATE_STATIC_LIBRARY`, and preserves `DYLD_LIBRARY_PATH`. Dependencies: `xcrun`/`find_program`, enabled languages global property. Integration role: normalizes archive creation for toolchains where `libtool` is the preferred static archive driver. Risks: command-template rewriting is generator/language sensitive; the `EXISTS` check appears to test the literal `CMAKE_LIBTOOL` token rather than `"${CMAKE_LIBTOOL}"`, which is easy to misread; environment injection mutates per-language rules globally. Study notes: this is build-rule surgery, not a target-level option.
