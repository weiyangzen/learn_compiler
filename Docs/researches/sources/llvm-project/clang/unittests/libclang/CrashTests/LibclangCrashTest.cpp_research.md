# Research: sources/llvm-project/clang/unittests/libclang/CrashTests/LibclangCrashTest.cpp

Source group: `group-006132-abd5d79d45ac`
Grouped report: `Docs/researches/groups/group-006132-abd5d79d45ac_research.md`

## `sources/llvm-project/clang/unittests/libclang/CrashTests/LibclangCrashTest.cpp`
Purpose: verifies libclang fatal error handler installation/uninstallation behavior under hard-failure conditions.
Important symbols: uses `LibclangParseTest`, `clang_toggleCrashRecovery`, `clang_install_aborting_llvm_fatal_error_handler`, `clang_uninstall_llvm_fatal_error_handler`, and `clang_parseTranslationUnit`; both tests are `EXPECT_DEATH`.
Dependencies/integration: depends on the shared test fixture from `TestUtils.h` and gtest death-test subprocess behavior; explicitly forces `death_test_style=threadsafe` because fork-based death tests interfere with signpost handles.
Risks/study notes: these tests are sensitive to exact fatal-error output and process behavior; they validate ABI-visible libclang C API hooks, not just internal logic.
