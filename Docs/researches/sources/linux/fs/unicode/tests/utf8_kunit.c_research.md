# Research: sources/linux/fs/unicode/tests/utf8_kunit.c

## Purpose
This file defines KUnit coverage for the Unicode UTF-8 normalization and casefolding subsystem. It verifies supported Unicode versions, byte-by-byte normalized output, casefolded output, and comparison helpers.

## Important APIs/Data Structures
`nfdi_test_data` stores source strings and expected NFDI decompositions. `nfdicf_test_data` stores source strings and expected NFDI plus casefold output. The test suite uses `struct unicode_map`, `struct utf8cursor`, `utf8_load()`, `utf8_unload()`, `utf8version_is_supported()`, `utf8nlen()`, `utf8ncursor()`, `utf8byte()`, `utf8_strncmp()`, and `utf8_strncasecmp()`.

## Control Flow
Suite initialization loads `UTF8_LATEST` into `test->priv`; suite exit unloads it. `check_supported_versions()` asserts support for selected known versions and rejects unavailable versions. `check_utf8_nfdi()` and `check_utf8_nfdicf()` compare normalized lengths, initialize cursors, then iterate `utf8byte()` output against expected byte arrays. `check_utf8_comparisons()` constructs `qstr` pairs and expects normalized/casefolded comparisons to report equality.

## Dependencies
The test depends on KUnit, `linux/unicode.h`, and internal `utf8n.h`. It also depends on the Unicode data table being loadable through the normal `utf8_load()` path.

## Integration Points
The Makefile builds this file under `CONFIG_UNICODE_NORMALIZATION_KUNIT_TEST`. The tests exercise both public exported APIs from `utf8-core.c` and internal normalization cursor functions from `utf8-norm.c`, with conditional exports available when the tests are modular.

## Risks
The vectors are compact and target representative behavior rather than exhaustive Unicode coverage. Some `qstr.len` values are set to the fixed backing-array size rather than `strlen()`, relying on embedded NUL termination and normalizer stop behavior. Version expectations must be kept aligned with the generated data table and `UTF8_LATEST`.

## Test/Build Signals
Build signals are successful compilation when `CONFIG_UNICODE`, `CONFIG_KUNIT`, and the normalization KUnit option are enabled. Runtime signal is a passing KUnit suite named `unicode_normalization`, covering supported versions, NFDI decomposition, NFDICF casefolding, and comparison equality.
