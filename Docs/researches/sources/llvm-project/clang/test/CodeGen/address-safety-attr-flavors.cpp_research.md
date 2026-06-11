# Research: sources/llvm-project/clang/test/CodeGen/address-safety-attr-flavors.cpp

Source group: `group-005737-6d5b8d639701`
Grouped report: `Docs/researches/groups/group-005737-6d5b8d639701_research.md`

## `sources/llvm-project/clang/test/CodeGen/address-safety-attr-flavors.cpp`
- Purpose: validates how Clang maps sanitizer enable/disable attributes to LLVM function attributes for ASan, KASan, HWASan, and KHWASan.
- Important symbols/config: `HasSanitizeAddress`, several `NoSanitize*` variants, and `DisableSanitizerInstrumentation`; RUN lines compile the same TU under each sanitizer flavor and check function attrs.
- Dependencies/integration: frontend attribute processing to IR attrs `sanitize_address`, `sanitize_hwaddress`, and `disable_sanitizer_instrumentation`.
- Visible rules:
  - ASan and KASan both emit `sanitize_address`.
  - HWASan and KHWASan both emit `sanitize_hwaddress`.
  - `no_sanitize("address")`, `no_sanitize_address`, and `no_sanitize("kernel-address")` suppress ASan/KASan but not HWASan.
  - `no_sanitize("hwaddress")` and `no_sanitize("kernel-hwaddress")` suppress HWASan/KHWASan but not ASan/KASan.
  - `disable_sanitizer_instrumentation` suppresses all of them and emits its own IR attr.
- Risks: attr spelling/semantics are cross-feature policy, so this test is sensitive to sanitizer-family unification changes.
- Study notes: this file is a good reference for the difference between sanitizer-family-specific suppression and the stronger “disable all sanitizer instrumentation” knob.
