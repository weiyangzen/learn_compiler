# Research: sources/llvm-project/clang/tools/driver/CMakeLists.txt

Source group: `group-006100-ef581fe19a69`
Grouped report: `Docs/researches/groups/group-006100-ef581fe19a69_research.md`

## `sources/llvm-project/clang/tools/driver/CMakeLists.txt`
Purpose: build/configure logic for the `clang` driver executable and related symlinks/post-build workflows.

Important symbols/configuration: declares large LLVM component link set; builds `clang` from `driver.cpp`, `cc1_main.cpp`, `cc1as_main.cpp`, `cc1gen_reproducer_main.cpp`; supports plugins, optional BOLT optimization, symlink creation (`clang++`, `clang-cl`, `clang-cpp`, optional `clang-dxc`), Apple plist embedding, and optional linker order files.

Dependencies/integration: central build orchestration for the top-level driver. It ties together generated headers, host-tool setup, platform-specific linker flags, and optional perf-training/BOLT scripts.

Risks/study notes: this file has a lot of conditional build behavior, especially around Apple packaging and BOLT; changes here can affect artifact names, post-build actions, and platform-specific link semantics without touching C++ code.
