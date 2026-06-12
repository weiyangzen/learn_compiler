# Research: sources/llvm-project/lldb/unittests/Language/ObjC/ObjCLanguageTest.cpp

## Purpose
Tests Objective-C method-name parsing and text matching for valid, invalid, and partially specified method names.

## Important APIs and Data Structures
`ObjCLanguage`, Objective-C method-name parser helpers, `LanguageType` enums, `StringRef`, optional values, and GMock matchers.

Parsed source signals:
- Includes: `"Plugins/Language/ObjC/ObjCLanguage.h"`, `"lldb/lldb-enumerations.h"`, `"gmock/gmock.h"`, `"gtest/gtest.h"`, `<optional>`, `"llvm/ADT/StringRef.h"`
- Local classes/structs: `TestCase`, `ObjCMethodTestCase`, `ObjCMethodNameTextFiture`
- Local test-generation macros: No local preprocessor test macros.
- Test cases or build targets: `ObjCLanguage.MethodNameParsing`, `ObjCLanguage.InvalidMethodNameParsing`, `ObjCMethodNameTextFiture.TestIsPossibleObjCMethodName`

## Control Flow
Tests enumerate method strings, parse class/category/selector pieces, reject malformed names, and run typed fixtures for method-name text matching.

The file has 157 lines. Its control surface is intentionally narrow: setup code creates the required LLDB subsystem state or fixtures, the test/build declarations exercise one behavior group, and assertions or CMake target declarations make the expected contract explicit.

## Dependencies
Direct dependencies visible from the file are: `"Plugins/Language/ObjC/ObjCLanguage.h"`, `"lldb/lldb-enumerations.h"`, `"gmock/gmock.h"`, `"gtest/gtest.h"`, `<optional>`, `"llvm/ADT/StringRef.h"`

Build-level dependencies visible from this file are: No CMake targets declared in this source file.

## Integration Points
Protects ObjC breakpoint resolution and symbol lookup for `-[Class selector:]` and `+[Class selector:]` forms.

The integration boundary is the public or plugin-internal LLDB API named above, not unrelated project code. This report intentionally stays within the listed source file and its directly included/tested contracts.

## Risks
ObjC category syntax and selector colons create ambiguous strings; parser relaxations can accept invalid names or reject valid breakpoint input.

When changing nearby implementation code, preserve the observable contracts asserted here before broadening the tests. Platform gates and fixture staging are part of the contract where present.

## Test/Build Signals
Built by `LanguageObjCTests`; failures indicate ObjC language parser behavior changed.

Primary verification signal from this file: `ObjCLanguage.MethodNameParsing`, `ObjCLanguage.InvalidMethodNameParsing`, `ObjCMethodNameTextFiture.TestIsPossibleObjCMethodName`. In the LLDB tree these tests are normally exercised through the corresponding `add_lldb_unittest` target rather than by compiling the file standalone.
