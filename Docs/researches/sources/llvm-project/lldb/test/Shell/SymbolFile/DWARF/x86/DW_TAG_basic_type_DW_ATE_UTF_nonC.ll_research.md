# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/DW_TAG_basic_type_DW_ATE_UTF_nonC.ll

## Purpose
This LLVM IR test verifies LLDB maps DWARF `DW_TAG_basic_type` entries with `DW_ATE_UTF` by bit size for non-C-family language names such as D `char`, `wchar`, and `dchar`.

## Important APIs/Data Structures
The IR defines D globals `utf8`, `utf16`, and `utf32` as string-like structs with pointer members to `DIBasicType` values encoded as `DW_ATE_UTF` at 8, 16, and 32 bits.

## Control Flow
Clang compiles the IR to an object, LLDB runs `type lookup string`, `type lookup wstring`, and `type lookup dstring`, and FileCheck validates pointers as `char8_t *`, `char16_t *`, and `char32_t *`.

## Dependencies
It depends on LLVM IR debug metadata support, Clang object emission, LLDB type lookup, and FileCheck.

## Integration Points
The test targets LLDB's DWARF-to-Clang basic type mapping for language-specific UTF encodings and module/type lookup display.

## Risks
Name-only mapping would conflate D names or fail to map them to Clang character types. Output may differ before/after process launch, as noted in the source.

## Test and Build Signals
Success is the three struct type renderings with correctly sized UTF pointer types.
