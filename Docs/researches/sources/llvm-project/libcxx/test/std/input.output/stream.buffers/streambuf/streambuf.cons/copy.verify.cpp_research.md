# Research: sources/llvm-project/libcxx/test/std/input.output/stream.buffers/streambuf/streambuf.cons/copy.verify.cpp

## Purpose
This verify test checks that copying a `std::basic_streambuf` is not publicly available. The expected diagnostics encode the standard access control around the stream buffer copy constructor.

## Important APIs/Data Structures
- `std::basic_streambuf<char>` copy construction is the negative API surface under test.
- Derived test types expose attempts to reach protected behavior.
- `expected-error` annotations define the required compile-time failure.
- In-file synopsis/comments identify: `<streambuf>`; `template <class charT, class traits = char_traits<charT> >`; `class basic_streambuf;`; `basic_streambuf(const basic_streambuf& rhs);  // protected`.
- Local helper data structures/classes: `charT`, `traits`, `basic_streambuf`.

## Control Flow
- The file creates source expressions that try to copy stream buffers.
- The compiler is expected to reject those expressions at annotated locations.
- The test passes only if diagnostics match the verification comments.

## Dependencies
- Uses `<streambuf>` for the class under test.
- Uses libc++ verify-test infrastructure through `.verify.cpp` and diagnostic annotations.
- Direct includes in this file: `<streambuf>`, `<cassert>`.

## Integration Points
- Protects the public/protected boundary of `basic_streambuf`, which stream classes rely on to avoid accidental buffer copying.
- Complements positive protected-copy tests in the same constructor directory.

## Risks
- If copying becomes public, stream buffer ownership and pointer state can be duplicated unsafely.
- If diagnostics or access control drift, the verify test catches the API exposure change.

## Test/Build Signals
- expected compile diagnostics
- Build signal is expected compilation failure with matching diagnostics, not executable output.
