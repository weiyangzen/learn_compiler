# Research: sources/llvm-project/clang/test/ClangScanDeps/no-werror.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/no-werror.cpp`
Simple regression ensuring dependency scanning is not derailed by warnings that would otherwise escalate; it reuses a system header fixture and checks both clang and clang-cl flavored inputs. The visible source only supplies `MACRO 201411L` and includes `sys-header.h`, so the integration focus is command adjustment, not language semantics.
