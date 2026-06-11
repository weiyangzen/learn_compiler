# Research: sources/llvm-project/clang/test/CodeGenCXX/dllexport-pr26549.cpp

Source group: `group-005785-02c364f6ea16`
Grouped report: `Docs/researches/groups/group-005785-02c364f6ea16_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-pr26549.cpp`
Purpose: minimal regression for PR26549, where a trailing `dllexport` explicit instantiation previously crashed codegen. It uses `extern template struct MessageT<int>;` followed by `template struct __declspec(dllexport) MessageT<int>;` and checks exported assignment-operator emission.

Important symbol is `MessageT<int>`; the test is intentionally tiny and ends immediately after the instantiation to preserve the historical crash shape. Integration role: protects end-of-file finalization around exported explicit template instantiations. Risk/study note: this is mostly a crash/regression sentinel, not broad semantic coverage.
