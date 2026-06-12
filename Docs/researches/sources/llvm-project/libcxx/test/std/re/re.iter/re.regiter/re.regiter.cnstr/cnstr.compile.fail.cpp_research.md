# Research: sources/llvm-project/libcxx/test/std/re/re.iter/re.regiter/re.regiter.cnstr/cnstr.compile.fail.cpp

## Purpose
Negative compile test ensuring `std::regex_iterator` cannot be constructed from a temporary `std::regex` rvalue.

## Important APIs/Data Structures
`std::cregex_iterator`, the iterator-range constructor, `std::regex`, and the deleted rvalue-regex constructor are the important APIs.

## Control Flow
`main` attempts to construct a `cregex_iterator` over a phone-book buffer with an inline temporary regex. In the intended test harness this must fail to compile, proving the iterator cannot dangle a reference to a destroyed regex object.

## Dependencies
Includes <regex>, <cassert>, "test_macros.h". The file explicitly errors for pre-C++14 modes and is a `.compile.fail.cpp` test.

## Integration Points
The constructor stores or refers to regex state while iterating; this compile-time guard prevents lifetime bugs at the API boundary.

## Risks
If the deleted overload is accidentally enabled, users can create iterators with dangling regex references. If the constraint is too broad, valid lvalue-regex construction can be rejected.

## Test/Build Signals
negative compile test; success means the constructor is rejected; standard-version guards are part of the expected build matrix.
