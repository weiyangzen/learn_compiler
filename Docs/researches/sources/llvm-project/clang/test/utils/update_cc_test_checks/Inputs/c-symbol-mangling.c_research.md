# Research: sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/c-symbol-mangling.c

Source group: `group-006097-8a6e216702aa`
Grouped report: `Docs/researches/groups/group-006097-8a6e216702aa_research.md`

## `sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/c-symbol-mangling.c`
- Purpose: stresses updater handling when AST JSON `mangledName` does not directly match LLVM IR names.
- Important symbols/configuration: visibility variants (`hidden`, `protected`, `default`), globals `i1`/`i2`, `__fastcall` on Windows, ARM NEON case, and inline `UTC_ARGS` disable/enable blocks.
- Dependencies/integration: RUN lines cover ELF, Mach-O, MSVC, MinGW, Win32 x86, and Thumb Darwin, so this fixture is explicitly ABI/mangling-sensitive.
- Risks/study notes: the comments document a known gap for i386 `@fastcall@12`; this file is primarily about name matching robustness rather than semantic correctness.
