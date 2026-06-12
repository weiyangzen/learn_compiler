# Research: sources/linux/include/linux/string_helpers.h

## Purpose
Declares higher-level string utilities for size formatting, integer-array parsing, escaping/unescaping, case conversion, quotable duplication, replacement, and generated string arrays.

## Important APIs/data structures
`string_get_size()`, `parse_int_array()`, `parse_int_array_user()`, escape flag sets, `string_unescape*()`, `string_escape_mem*()`, `string_upper()`, `string_lower()`, `kstrdup_quotable*()`, `kstrdup_and_replace()`, `kasprintf_strarray()`, `kfree_strarray()`, and `devm_kasprintf_strarray()` are the main contracts.

## Control flow
Callers choose unit or escape flags, then helper implementations format, parse, or transform into caller-provided or allocated buffers. Inline wrappers select common flag combinations and support in-place unescaping.

## Dependencies
Depends on bit helpers, ctype, string choice helpers, core string APIs, user pointers, device-managed allocation, files, and task metadata.

## Integration points
Commonly used by drivers, sysfs/debugfs/procfs formatting, command-line parsing, and diagnostics that need escaped binary or non-printable data.

## Risks
Buffer lengths and flag combinations control truncation and escaping semantics. In-place unescape must only be used when the source is mutable and large enough. User parsing must preserve copy-from-user error handling.

## Test/build signals
String helper selftests, sysfs/debugfs output tests, sparse user-pointer checks, and KASAN reports around escape/unescape buffers are useful signals.
