# Research: sources/llvm-project/libcxx/test/std/input.output/iostream.objects/narrow.stream.objects/cin.sh.cpp

## Purpose

This source file is a libc++ conformance test for standard iostream object `cin` behavior. It lives in the iostream/input-output test tree and records the expected observable behavior for the standard-library facility named by its path and synopsis comments.

Relevant source synopsis:

- `QEMU does not detect EOF, when reading from stdin`
- `"echo -n" suppresses any characters after the output and so the test hangs.`
- `https://gitlab.com/qemu-project/qemu/-/issues/1963`
- `This test hangs on Android devices that lack shell_v2, which was added in`
- `Android N (API 24).`
- `<iostream>`
- `istream cin;`

## Important APIs/data structures

- Primary API/data structure under test: standard iostream object `cin` behavior.
- Local declarations and fixtures visible in the file include:
  - `int main(int, char**) {`
- Validation surface includes approximately 1 assertion, test-macro, or compile-diagnostic marker occurrence(s) in this file.
- Included headers/test helpers shape the API surface: <iostream>, <cassert>.

## Control flow

The C++ program is built and run through `RUN:` lines, with stdout or stderr redirected to a temporary file and compared with an expected byte sequence. The `main` body writes to the standard stream or print API under test.

## Dependencies

- Headers: <iostream>, <cassert>.
- Lit metadata: UNSUPPORTED: LIBCXX-PICOLIBC-FIXME; UNSUPPORTED: LIBCXX-ANDROID-FIXME && android-device-api={{2[1-3]}}; RUN: %{build}; RUN: echo -n 1234 > %t.input; RUN: %{exec} %t.exe < %t.input.

## Integration points

Integrates with standard stream object startup, redirection, locale, and platform text-mode coverage.

## Risks

- lit metadata means results are configuration-sensitive and may be skipped or expected-failing on some platforms.
- format-string diagnostics, Unicode handling, and `to_chars` availability are implementation-sensitive.
- byte-for-byte output comparisons are sensitive to newline, buffering, and platform stream translation.

## Test/build signals

- Expected signal is successful build/run under lit plus exact comparison of redirected output when `diff` is present.
- Skips or expected failures are controlled by: UNSUPPORTED: LIBCXX-PICOLIBC-FIXME; UNSUPPORTED: LIBCXX-ANDROID-FIXME && android-device-api={{2[1-3]}}; RUN: %{build}; RUN: echo -n 1234 > %t.input; RUN: %{exec} %t.exe < %t.input.
