# Research: sources/llvm-project/libc/cmake/modules/LibcConfig.cmake

**Purpose:** Implements JSON-backed configuration loading and documentation generation for LLVM libc options.

**Important APIs/Data Structures:** Exposes `read_libc_config`, `load_libc_config`, and `generate_config_doc`. The expected JSON shape is a top-level map of option groups, each containing option objects with at least a `value` key and, for docs, a `doc` key.

**Control Flow:** `read_libc_config` registers existing config files as `CMAKE_CONFIGURE_DEPENDS`, parses group and option members through CMake `string(JSON ...)`, checks for empty groups and duplicate option names, and returns a list of one-option JSON fragments. `load_libc_config` validates that each named option is already defined, skips command-line-protected overrides, reads the option value, and sets it in the parent scope. `generate_config_doc` walks the same JSON structure and emits an RST configure-options document.

**Dependencies:** Depends only on CMake JSON support, file commands, and caller-provided option variables. It consumes the `config.json` files in this work item.

**Integration Points:** Platform config files use this module to override base libc defaults during CMake configuration. The generated documentation mirrors the config schema and helps keep user-facing option docs synchronized with defaults.

**Risks:** The parser has strict expectations: duplicate option names, empty groups, invalid JSON, missing predefined variables, or missing `doc` fields for documentation are fatal. Typographical mistakes in `ERROR_VARIABLE` names can make diagnostics less clear.

**Test/Build Signals:** CMake configure is the main validation path. Changing any config JSON should trigger reconfiguration through `CMAKE_CONFIGURE_DEPENDS`; invalid options should fail before build targets are generated.
