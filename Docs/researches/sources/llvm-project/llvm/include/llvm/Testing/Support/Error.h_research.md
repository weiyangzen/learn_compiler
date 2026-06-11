# Research: sources/llvm-project/llvm/include/llvm/Testing/Support/Error.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/Testing/Support/Error.h`
Purpose: gMock/gTest matchers and helper macros for asserting on `llvm::Error` and `llvm::Expected<T>`. Important symbols: `TakeError`, `TakeExpected`, matcher classes `ValueMatchesMono/Poly`, `ErrorMatchesMono`, `ErrorMessageMatches`, macros `EXPECT_THAT_ERROR`, `EXPECT_THAT_EXPECTED`, and public matchers `Succeeded`, `Failed`, `FailedWithMessage`, `HasValue`. Dependencies: `llvm/Support/Error.h`, local `SupportHelpers.h`, gMock matcher APIs. Integration role: test-only adapter layer that turns move-only LLVM error types into printable/matchable holders. Risks/study notes: `TakeExpected(Expected<T> &&)` forwards to the lvalue overload by binding the named rvalue reference, so ownership/lifetime semantics rely on how `ExpectedHolder` references `Exp`; matcher behavior for multi-error `ErrorList` is explicit (`multiple errors` rejected for typed `Failed<InfoT>`).
