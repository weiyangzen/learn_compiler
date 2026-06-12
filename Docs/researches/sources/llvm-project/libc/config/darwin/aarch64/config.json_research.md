# Research: sources/llvm-project/libc/config/darwin/aarch64/config.json

**Purpose:** Provides JSON configuration defaults or overrides for Darwin aarch64 LLVM libc builds.

**Important APIs/Data Structures:** Top-level option groups are `setjmp`. The file defines 1 option values; representative entries are `LIBC_CONF_SETJMP_AARCH64_RESTORE_PLATFORM_REGISTER`=False.

**Control Flow:** `LibcConfig.cmake` reads this file during CMake configuration. Each group is iterated, each option object is read, and `load_libc_config` overrides an already-defined CMake variable unless the caller protected it as a command-line override.

**Dependencies:** Depends on the schema expected by `LibcConfig.cmake`: top-level groups, option names that already exist as CMake variables, and `value` fields. Documentation generation additionally expects `doc` fields when this file is used as a doc source.

**Integration Points:** These values tune errno, threading, printf/scanf, math, codegen, and platform behavior before libc targets are configured. Platform override files layer on top of the generic config.

**Risks:** An option typo is fatal because `load_libc_config` requires the variable to be predefined. Value strings that encode macro expressions must remain valid for generated config headers and compile definitions. Platform overrides can unintentionally disable tests or features if they diverge from the entrypoint/header lists.

**Test/Build Signals:** CMake configure validates JSON syntax, option names, and override application. Downstream compile and test behavior validates that the selected configuration is compatible with the platform target set.
