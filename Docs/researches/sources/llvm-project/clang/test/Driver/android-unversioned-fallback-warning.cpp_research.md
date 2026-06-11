# Research: sources/llvm-project/clang/test/Driver/android-unversioned-fallback-warning.cpp

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/android-unversioned-fallback-warning.cpp`
Purpose: checks warnings when versioned Android target directories are unavailable and the driver falls back to unversioned include/lib/runtime directories for API 21, while API 23+ uses versioned paths without warning. Integration role: user-facing diagnostic coverage for Android install-dir fallback logic. Risk is warning-text and path-format fragility.
