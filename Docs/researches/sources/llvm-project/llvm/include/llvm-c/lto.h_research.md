# Research: sources/llvm-project/llvm/include/llvm-c/lto.h

Source group: `group-006149-3ba83ecd20c5`
Grouped report: `Docs/researches/groups/group-006149-3ba83ecd20c5_research.md`

## `sources/llvm-project/llvm/include/llvm-c/lto.h`
- Purpose: public C API for full LTO and ThinLTO workflows over LLVM bitcode/object inputs.
- Important symbols/config: `LTO_API_VERSION 30`; symbol-attribute, debug-model, and PIC-model enums; opaque module/codegen/input refs; module loaders from files, memory, fds, and context-specific constructors; symbol/introspection APIs; diagnostics handler; codegen configuration and compile/optimize entry points; ThinLTO generator/process/query APIs; cache-control knobs.
- Dependencies/integration: uses `ExternC.h`, standard C/C++ headers, and platform `off_t`; this is a separate public surface from the generic `llvm-c` APIs and is ABI-versioned explicitly.
- Risks/study notes: many APIs rely on implicit global error state via `lto_get_error_message()` rather than explicit error objects. Context compatibility rules are strict: some modules are thread-safe/local-context only and must not be mixed into a shared `lto_code_gen_t`. The API also contains longstanding compatibility baggage and typoed comments, which suggests maturity but also historical layering.
