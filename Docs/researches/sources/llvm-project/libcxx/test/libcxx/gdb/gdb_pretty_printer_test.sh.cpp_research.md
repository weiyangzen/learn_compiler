# Research: sources/llvm-project/libcxx/test/libcxx/gdb/gdb_pretty_printer_test.sh.cpp

## Purpose
Exercises libc++ GDB Python pretty printers for a wide set of standard-library objects, comparing debugger-rendered values with expected text or regexes embedded in the test program.

## Important APIs and Data Structures
- Headers/imports: `<bitset>`, `<deque>`, `<list>`, `<map>`, `<memory>`, `<queue>`, `<set>`, `<sstream>`, `<stack>`, `<string>`, `<tuple>`, `<unordered_map>`, `<unordered_set>`, `"test_macros.h"`.
- Local declarations: `template <typename Type>`; `template <typename TypeToPrint> void ComparePrettyPrintToChars(`; `template <typename TypeToPrint> void ComparePrettyPrintToRegex(`; `template <typename TypeToPrint>`; `struct example_struct {`; `template <typename T> class UncompressibleAllocator : public std::allocator<T> {`; `template <class U>`; `struct rebind {`.
- Representative tested expressions: `std::string value,`; `template <typename T> class UncompressibleAllocator : public std::allocator<T> {`; `std::string return_short_string() {`; `std::basic_string<char, std::char_traits<char>, UncompressibleAllocator<char>>`; `std::string short_string("kdjflskdjf");`; `using string_view = std::string_view;`; `std::string_view i_am_empty;`; `std::string source_string("to be or not to be");`.
- Test support data structures/helpers come from `"test_macros.h"`.

## Control Flow
The runtime path enters `main` or a template test helper, constructs the library objects under test, executes the representative operations, and relies on `assert`/`static_assert` for pass/fail signals.
Entry/helper shape observed in the source: `template <typename Type>`; `template <typename TypeToPrint> void ComparePrettyPrintToChars(`; `template <typename TypeToPrint> void ComparePrettyPrintToRegex(`; `template <typename TypeToPrint>`; `struct example_struct {`.
The operation sequence is visible through expressions such as: `std::string value,`; `template <typename T> class UncompressibleAllocator : public std::allocator<T> {`; `std::string return_short_string() {`; `std::basic_string<char, std::char_traits<char>, UncompressibleAllocator<char>>`; `std::string short_string("kdjflskdjf");`.

## Dependencies
- Lit directive: `REQUIRES: host-has-gdb-with-python`
- Lit directive: `REQUIRES: locale.en_US.UTF-8`
- Lit directive: `REQUIRES: optimization=none`
- Lit directive: `UNSUPPORTED: no-localization`
- Lit directive: `UNSUPPORTED: c++03`
- Lit directive: `UNSUPPORTED: target=arm{{.*}}`
- Lit directive: `UNSUPPORTED: android`
- Lit directive: `UNSUPPORTED: windows`
- Lit directive: `RUN: %{cxx} %{flags} %s -o %t.exe %{compile_flags} -g %{link_flags}`
- Lit directive: `RUN: env LANG=en_US.UTF-8 %{gdb} -nx -batch -iex "set autoload off" -ex "source %S/../../../utils/gdb/libcxx/printers.py" -ex "python register_libcxx_printer_loader()" -ex "source %S/gdb_pretty_printer_test.py" %t.exe`
- Shared libc++ test helper: `"test_macros.h"`

## Integration Points
- Classified as a libc++ test support file; lit uses the filename suffix and directory placement to choose compile, verify, runtime, or configuration handling.
- Shares portability and fixture logic with the broader libc++ test harness through the quoted helper headers listed above.

## Risks
- The lit gates document known unsupported or expected-failure environments; moving or broadening the test without preserving them can create false failures.
- Several checks target libc++ internal headers and names, so internal refactors can break the tests even when public standard behavior is unchanged.

## Test and Build Signals
- Source size: 775 lines; test kind: test support file.
- Active lit metadata: `REQUIRES: host-has-gdb-with-python`; `REQUIRES: locale.en_US.UTF-8`; `REQUIRES: optimization=none`; `UNSUPPORTED: no-localization`; `UNSUPPORTED: c++03`; `UNSUPPORTED: target=arm{{.*}}`; `UNSUPPORTED: android`; `UNSUPPORTED: windows`.
