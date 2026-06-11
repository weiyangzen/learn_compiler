# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/AddressSanitizer.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/AddressSanitizer.h`
- Purpose: declares the module-level AddressSanitizer pass API and the compact `ASanAccessInfo` helper.
- Important symbols: `AddressSanitizerOptions` (kernel mode, recovery, use-after-scope/return, call threshold, poisoning size, version check), `AddressSanitizerPass`, `ASanAccessInfo`.
- Dependencies/integration: module pass that may add `asan.module_ctor` to `llvm.global_ctors`; depends on `AddressSanitizerOptions.h` enums for ctor/dtor/UAR policy.
- Risks/study notes: many options are ABI/runtime-coupled; constructor flags `UseGlobalGC`, `UseOdrIndicator`, ctor/dtor kinds influence emitted globals/runtime hooks, not just local instrumentation style.
