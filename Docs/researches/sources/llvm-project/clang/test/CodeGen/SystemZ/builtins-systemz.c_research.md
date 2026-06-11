# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz.c

Source group: `group-005719-a6720cbf085b`
Grouped report: `Docs/researches/groups/group-005719-a6720cbf085b_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz.c`
- Purpose: codegen coverage for non-zvector SystemZ builtins, mainly hardware transactional memory and one EH helper.
- Important symbols: `test_htm1`, `test_htmxl1`, `test_eh_return_data_regno`; globals `g`, `global_tdb`, `global`.
- Configuration: `-target-cpu zEC12`, tested in both C and C++ modes.
- Dependencies: `<htmintrin.h>`, `<htmxlintrin.h>`, LLVM intrinsics like `llvm.s390.tbegin`, `tend`, `tabort`, `ntstg`, `ppa.txassist`, `etnd`.
- Integration role: checks direct builtin lowering and library-style wrapper APIs (`__TM_*`) map to the same backend operations.
- Risks: `__TM_*` helper result semantics are not checked deeply here; most assertions only ensure calls exist, not surrounding control logic.
- Study notes: good entry point for SystemZ HTM support, especially `tbegin_retry*` lowering into `txassist`.
