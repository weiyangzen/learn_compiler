# Research: sources/llvm-project/libcxx/test/libcxx/input.output/filesystems/nodiscard.verify.cpp

## Purpose
Verifies `[[nodiscard]]` diagnostics for the `filesystems` libc++ APIs by intentionally discarding observer or operation return values.

## Important APIs and Data Structures
- Headers/imports: `<filesystem>`, `<string>`, `<string_view>`, `"test_macros.h"`.
- Local declarations: `void test() {`.
- Representative tested expressions: `const auto op = std::filesystem::copy_options::none;`; `const std::filesystem::directory_entry de;`; `std::error_code ec;`; `de.last_write_time();`; `de.last_write_time(ec);`; `const std::filesystem::directory_iterator di;`; `std::filesystem::begin(di);`; `std::filesystem::end(di);`.
- Test support data structures/helpers come from `"test_macros.h"`.

## Control Flow
The compiler parses the translation unit and the Clang verify harness matches the annotated `expected-*` diagnostics. Success means the intended expressions fail or warn at the annotated locations, not that a runtime path completed.
Entry/helper shape observed in the source: `void test() {`.
The annotated diagnostic examples include: `op & op; // expected-warning {{ignoring return value of function declared with 'nodiscard' attribute}}`; `op | op; // expected-warning {{ignoring return value of function declared with 'nodiscard' attribute}}`; `op ^ op; // expected-warning {{ignoring return value of function declared with 'nodiscard' attribute}}`; `~op; // expected-warning {{ignoring return value of function declared with 'nodiscard' attribute}}`.

## Dependencies
- Lit directive: `REQUIRES: std-at-least-c++17`
- Lit directive: `UNSUPPORTED: no-filesystem`
- Lit directive: `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS`
- Shared libc++ test helper: `"test_macros.h"`

## Integration Points
- Classified as a libc++ diagnostic verify test; lit uses the filename suffix and directory placement to choose compile, verify, runtime, or configuration handling.
- Integrates with Clang verify diagnostics through `expected-error`, `expected-warning`, or related comments.
- Shares portability and fixture logic with the broader libc++ test harness through the quoted helper headers listed above.

## Risks
- Diagnostic wording, overload resolution, and attribute placement are fragile because success depends on exact `expected-*` annotations.
- The lit gates document known unsupported or expected-failure environments; moving or broadening the test without preserving them can create false failures.
- Filesystem tests are sensitive to platform support, permissions, path encoding, timestamp precision, and cleanup of temporary resources.

## Test and Build Signals
- Source size: 454 lines; test kind: diagnostic verify test.
- Active lit metadata: `REQUIRES: std-at-least-c++17`; `UNSUPPORTED: no-filesystem`; `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS`.
- Verify signal: 168 `expected-*` diagnostic annotation lines must match compiler output.
