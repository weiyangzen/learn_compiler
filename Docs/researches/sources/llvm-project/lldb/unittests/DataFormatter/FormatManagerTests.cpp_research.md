# Research: sources/llvm-project/lldb/unittests/DataFormatter/FormatManagerTests.cpp

## Purpose
This unit test validates `FormatManager::GetCandidateLanguages` for C, C++, and Objective-C language variants. It protects formatter language fallback behavior.

## Important APIs/data structures
The test uses `lldb_private::FormatManager`, `lldb::LanguageType`, and language enum values including `eLanguageTypeC`, `eLanguageTypeC89`, `eLanguageTypeC99`, `eLanguageTypeC11`, `eLanguageTypeC_plus_plus`, `eLanguageTypeC_plus_plus_03`, `eLanguageTypeC_plus_plus_11`, `eLanguageTypeC_plus_plus_14`, and `eLanguageTypeObjC`.

## Control flow
The test first expects C and C++ language variants to return candidate languages `{C_plus_plus, ObjC}`. It then changes the expected candidate vector to `{ObjC}` and verifies Objective-C returns only Objective-C.

## Dependencies
The file depends on `lldb/DataFormatters/FormatManager.h`, LLDB language enumerations, STL vectors, and gtest.

## Integration points
Formatter candidate language selection controls which language-specific formatter categories may be considered for a value. The tested fallback allows C/C++ values to use C++ and Objective-C formatter candidates where appropriate.

## Risks
The test covers only a subset of language enums and only exact vector equality/order. It does not validate formatter lookup itself, category enablement, or other language families.

## Test/build signals
Passing tests indicate stable candidate-language fallback order for core C-family languages. Failures suggest intentional or accidental changes in formatter language compatibility.
