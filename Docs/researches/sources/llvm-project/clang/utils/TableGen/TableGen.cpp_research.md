# Research: sources/llvm-project/clang/utils/TableGen/TableGen.cpp

Source group: `group-006136-80b24c39da24`
Grouped report: `Docs/researches/groups/group-006136-80b24c39da24_research.md`

## `sources/llvm-project/clang/utils/TableGen/TableGen.cpp`
Purpose: top-level `clang-tblgen` driver. It defines the `-gen-*` action space and dispatches each selected action to the corresponding backend emitter.

Important symbols/configuration:
- `enum ActionType` is the authoritative list of supported Clang TableGen backends.
- `cl::opt<ActionType> Action` binds CLI spellings like `gen-arm-sve-header`, `gen-arm-sme-builtins-json`, etc.
- `ClangTableGenMain()` is a large switch from `Action` to `Emit*` backend functions.
- `main()` wraps LLVM’s `TableGenMain`, sets stack traces/signal handlers, and disables LeakSanitizer when ASan is enabled.

Dependencies/integration:
- Depends on `TableGenBackends.h` declarations and LLVM command-line/TableGen runtime.
- This is the integration point that makes `SveEmitter.cpp` reachable from the build via actions like `gen-arm-sve-builtins`.

Risks:
- Action list duplication is manual: enum, CLI option table, and switch must stay synchronized.
- Several descriptions have minor typos; harmless functionally, but easy to miss when adding new actions.

Study notes:
- For a new backend, this file is the registration site: add enum value, CLI `clEnumValN`, and switch arm.
- SVE/SME-related actions here directly correspond to the `EmitSve*`/`EmitSme*` functions in `SveEmitter.cpp`.
