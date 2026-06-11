# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args-checked-ptr.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args-checked-ptr.cpp`
Purpose: lit test for `alpha.webkit.UncheckedCallArgsChecker`, exercising unchecked `CheckedObj*`/reference arguments across free functions, methods, operators, default args, casts, conditionals, and explicit temporaries.  
Key symbols/deps: `provide`, `consume_refcntbl`, `CheckedPtr`, `CheckedRef`, `[[clang::suppress]]`, `expected-warning`; integration role is broad behavioral coverage, with study focus on guardian propagation vs. raw extraction and risks around hidden `this`, defaulted params, and cast chains.
