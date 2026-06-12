# Research: sources/llvm-project/lldb/unittests/DAP/JSONUtilsTest.cpp

## Purpose
This test validates DAP JSON helper behavior for typed integer extraction and memory-reference decoding. It protects parsing utilities that many DAP protocol structures and request handlers depend on.

## Important APIs/data structures
The file exercises `GetInteger<T>`, `DecodeMemoryReference`, `llvm::json::Object`, `llvm::json::Value`, `llvm::json::Path::Root`, and LLDB `addr_t`/`LLDB_INVALID_ADDRESS`.

## Control flow
The integer tests build JSON objects and verify extraction succeeds for integer values and fails for missing, floating-point, and string values. The memory-reference tests check direct string decoding, optional object-field decoding, required-field errors, non-object input, non-string values, and malformed non-hex references.

## Dependencies
The test depends on `JSONUtils.h`, LLDB address definitions, LLVM JSON support, LLVM expected/error matchers, gtest, and `std::optional`.

## Integration points
`DecodeMemoryReference` is used where DAP encodes addresses as strings such as `0x123`. `GetInteger<T>` supports robust typed extraction from request objects without accepting lossy or stringly typed values.

## Risks
The tests cover hexadecimal memory references but do not test maximum valid address boundaries beyond malformed cases, whitespace, uppercase prefixes, or signed integer overflow for `GetInteger<T>`.

## Test/build signals
Passing tests signal stable JSON validation and error messages for memory references. Failures can indicate schema strictness drift, changed diagnostics, or unsafe acceptance of malformed address input.
