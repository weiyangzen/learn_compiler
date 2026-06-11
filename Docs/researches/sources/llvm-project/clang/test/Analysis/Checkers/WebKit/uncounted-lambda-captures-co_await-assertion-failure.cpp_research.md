# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-lambda-captures-co_await-assertion-failure.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-lambda-captures-co_await-assertion-failure.cpp`
Purpose: crash regression for `webkit.UncountedLambdaCapturesChecker` in a C++20 coroutine/lambda nesting shape.  
Key symbols/deps: forwarding template `foo`, nested `[&]` lambda, `co_await` on another lambda invocation; integration role is parser/AST robustness only.
