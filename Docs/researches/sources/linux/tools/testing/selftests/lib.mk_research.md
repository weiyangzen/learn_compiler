# Research: sources/linux/tools/testing/selftests/lib.mk

## Purpose
Common make include for Linux kselftests, defining compiler selection, output path handling, build rules, run/install/clean targets, and shared CFLAGS.

## Important APIs/Data Structures
Defines variables such as `OUTPUT`, `selfdir`, `top_srcdir`, `KHDR_INCLUDES`, `TOOLS_INCLUDES`, `TEST_GEN_PROGS`, `TEST_PROGS`, and macros including `RUN_TESTS`, `INSTALL_INCLUDES`, `INSTALL_RULE`, and `CLEAN`.

## Control Flow
The make logic selects Clang or GCC, derives cross-target flags, normalizes generated test output paths, builds common targets, runs tests through `kselftest/runner.sh`, installs generated artifacts and includes, emits test names, and cleans generated files/modules.

## Dependencies
Depends on GNU make, compiler toolchains, kernel headers, `runner.sh`, `rsync`, and optional kbuild integration for out-of-tree builds.

## Integration Points
Included by the listed `lib`, `livepatch`, and `liveupdate` Makefiles. Also delegates module builds through `TEST_GEN_MODS_DIR`.

## Risks
Cross-compile configuration can fail if neither `CROSS_COMPILE` nor a Clang target is available. Install/run behavior differs for in-tree and out-of-tree builds.

## Test/Build Signals
Signals include successful `all`, `run_tests`, `install`, `emit_tests`, and `clean` targets and concise build messages when `V` is not set.
