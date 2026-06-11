# Research: sources/llvm-project/llvm/include/llvm/Demangle/DemangleConfig.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/Demangle/DemangleConfig.h`
Configuration/portability macros for the demangler library, intentionally avoiding `LLVMSupport` dependencies except for `llvm-config.h`. Important symbols are compiler-feature probes, `DEMANGLE_*` attributes, `DEMANGLE_NAMESPACE_*`, `DEMANGLE_ASSERT`, and `DEMANGLE_ABI` export control. Dependencies are compile-time environment macros and `llvm-config.h`. Integration-wise this header defines the build/ABI behavior of all exported demangling functions. Risk/study note: visibility/export rules differ across static/shared and Windows/non-Windows builds, so ABI mismatches often start here.
