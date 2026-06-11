# Research: sources/llvm-project/llvm/include/llvm/Support/Error.h

Source group: `group-006233-90609669b769`
Grouped report: `Docs/researches/groups/group-006233-90609669b769_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/Error.h`
- Purpose: LLVM’s main recoverable-error framework, centered on `Error` and `Expected<T>` with mandatory checking/consumption semantics.
- Important symbols: `ErrorInfoBase`/`ErrorInfo<ThisErrT>`, `Error`, `ErrorSuccess`, `make_error`, `ErrorList`/`joinErrors`, `Expected<T>`, `cantFail`, `checkNotNull`, `handleErrors`/`handleAllErrors`/`visitErrors`/`handleExpected`, `consumeError`, `expectedToOptional`, `ErrorAsOutParameter`, `ExpectedAsOutParameter`, `ECError`, `StringError`, `FileError`, `ExitOnError`, `wrap`/`unwrap`.
- Dependencies/integration: pulls in C bindings (`llvm-c/Error.h`), formatting/logging (`Twine`, `Format`, `raw_ostream`), legacy bridges (`ErrorOr`, `std::error_code`), and ABI-breaking debug checks. This header is the hub that lets newer LLVM code propagate typed errors while still interoperating with older `error_code` APIs.
- Risks/study notes: the checked-state discipline is the key invariant. Unchecked `Error`/`Expected` destruction aborts in ABI-checking builds; `takeError()` leaves `Expected` indeterminate except for destruction; handler signatures are constrained by `ErrorHandlerTraits`; `cantFail` and `checkNotNull` intentionally turn impossible states into `llvm_unreachable`.
