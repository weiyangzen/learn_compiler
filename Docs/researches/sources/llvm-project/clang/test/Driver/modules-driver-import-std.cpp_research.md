# Research: sources/llvm-project/clang/test/Driver/modules-driver-import-std.cpp

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/modules-driver-import-std.cpp`
- Purpose: verifies `-fmodules-driver` can discover and use standard-library modules from a manifest and report module-import remarks.
- Important symbols/configuration: fake `libc++.modules.json` provides `std` and `std.compat`; `main.cpp` imports both. Checks remarks for direct import and nested `std` import into `std.compat`.
- Dependencies/integration: discovery depends on fake `libc++.so/.a`, `-resource-dir`, and `--sysroot`.
- Risks/study notes: small but critical end-to-end proof that manifest discovery and import wiring work in a real compile, not just `-###`.
