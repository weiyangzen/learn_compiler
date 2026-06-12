# Research: sources/llvm-project/libcxx/test/std/re/re.alg/re.alg.search/basic.compile.fail.cpp

## Purpose
This negative compile test verifies that the C++14 deleted overload of `std::regex_search` rejects rvalue `std::basic_string` inputs when a `match_results` object would store iterators into a temporary.

## Important APIs/Data Structures
The key API is the deleted overload `regex_search(const basic_string&&, match_results<...>&, const basic_regex&, match_flag_type)`. The test uses `std::smatch`, `std::regex`, and an rvalue `std::string("abcde")`.

## Control Flow
The file checks `TEST_STD_VER < 14` with `#error` because the deleted overload is C++14-and-later behavior. `main` then attempts to call `std::regex_search(std::string("abcde"), m, re)`, which should fail compilation.

## Dependencies
The file includes `<regex>`, `<cassert>`, and `test_macros.h`. It is a compile-fail test rather than a runtime assertion test.

## Integration Points
This integrates with overload resolution and API safety in `<regex>`. It protects against dangling iterators in `std::match_results` by ensuring the unsafe temporary-string overload remains deleted.

## Risks
If the overload is accidentally made viable, code can compile while leaving `smatch` with invalid iterators after the temporary string is destroyed. If constraints are too broad, valid lvalue calls could be rejected.

## Test/Build Signals
This `.compile.fail.cpp` test passes when compilation fails for the rvalue-string call under C++14 or later. A successful compilation is a regression.
