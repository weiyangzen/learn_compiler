# Research: sources/linux/rust/macros/kunit.rs

## Purpose
This file implements `#[kunit_tests(...)]`, allowing inline Rust modules with `#[test]` functions to register as Linux KUnit suites when `CONFIG_KUNIT=y`.

## Important APIs/Data Structures
The crate-visible API is `kunit_tests(test_suite: Ident, module: ItemMod) -> Result<TokenStream>`. It processes `syn::ItemMod` contents, generates wrapper functions for test cases, a `TEST_CASES` array of `kernel::bindings::kunit_case`, and a `kernel::kunit_unsafe_test_suite!` invocation.

## Control Flow
The macro rejects suite names longer than 255 bytes and rejects non-inline modules. It adds `#[cfg(CONFIG_KUNIT="y")]` to the module. It scans module items: non-functions pass through; functions without `#[test]` pass through; functions with `#[test]` have the test attribute removed, get local `assert!` and `assert_eq!` macro overrides, and gain an unsafe extern wrapper that sets KUnit status, applies any function cfg attributes, calls the Rust test, and checks the result. It appends a null-terminated sentinel test case through `pin_init::zeroed()`.

## Dependencies
It depends on `syn` item parsing, `quote`, `CString`, `LitCStr`, `helpers::file`, and kernel KUnit helper macros and bindings.

## Integration Points
The output integrates Rust test functions into the C KUnit registration model. It maps Rust assertions into `kernel::kunit_assert!` and `kernel::kunit_assert_eq!`, preserving per-test `#[cfg]` attributes on generated wrappers.

## Risks
The macro only supports inline modules, and its local assertion macro injection may interact with user-defined macros in surprising ways. It uses unsafe writes through the raw KUnit pointer. Suite and test names must be valid C strings. The generated wrapper marks tests skipped until the cfg-gated block runs.

## Test/Build Signals
Build signals include successful expansion under `CONFIG_KUNIT=y` and omission under other configs. Runtime signal is KUnit discovering each `#[test]` function and reporting success, failure, or skipped status.
