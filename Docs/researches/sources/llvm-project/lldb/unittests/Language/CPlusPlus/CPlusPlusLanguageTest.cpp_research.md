# Research: sources/llvm-project/lldb/unittests/Language/CPlusPlus/CPlusPlusLanguageTest.cpp

## Purpose
Covers C++ method-name parsing, context/identifier splitting, path containment checks, alternate mangling generation, parser matching, and mangling substitution.

## Important APIs and Data Structures
`CPlusPlusLanguage`, `CPlusPlusNameParser`, `MethodName`, `ExtractContextAndIdentifier`, `GenerateAlternateFunctionManglings`, `Mangled`, plugin initialization, and test fixtures for mangling substitution.

Parsed source signals:
- Includes: `"Plugins/Language/CPlusPlus/CPlusPlusLanguage.h"`, `"Plugins/Language/CPlusPlus/CPlusPlusNameParser.h"`, `"TestingSupport/SubsystemRAII.h"`, `"lldb/lldb-enumerations.h"`, `"llvm/Support/Error.h"`, `"llvm/Testing/Support/Error.h"`, `"gmock/gmock.h"`, `"gtest/gtest.h"`, `<optional>`
- Local classes/structs: `TestCase`, `ManglingSubstitutorTestCase`, `ManglingSubstitutorTestFixture`, `ManglingSubstitutorStructorTestFixture`
- Local test-generation macros: No local preprocessor test macros.
- Test cases or build targets: `CPlusPlusLanguage.MethodNameParsing`, `CPlusPlusLanguage.InvalidMethodNameParsing`, `CPlusPlusLanguage.ContainsPath`, `CPlusPlusLanguage.ExtractContextAndIdentifier`, `CPlusPlusLanguage.GenerateAlternateFunctionManglings`, `CPlusPlusLanguage.CPlusPlusNameParser`, `CPlusPlusLanguage.DoesNotMatchCxx`, `CPlusPlusLanguage.MatchesCxx`, `ManglingSubstitutorTestFixture.Type`, `ManglingSubstitutorStructorTestFixture.Structors`, `CPlusPlusLanguage.ManglingSubstitutor_StructorAlias`

## Control Flow
Tests enumerate many demangled and mangled C++ spellings, parse them, compare basename/context/arguments/qualifiers, check invalid cases, and exercise mangling substitutions for constructors/destructors and ABI tags.

The file has 616 lines. Its control surface is intentionally narrow: setup code creates the required LLDB subsystem state or fixtures, the test/build declarations exercise one behavior group, and assertions or CMake target declarations make the expected contract explicit.

## Dependencies
Direct dependencies visible from the file are: `"Plugins/Language/CPlusPlus/CPlusPlusLanguage.h"`, `"Plugins/Language/CPlusPlus/CPlusPlusNameParser.h"`, `"TestingSupport/SubsystemRAII.h"`, `"lldb/lldb-enumerations.h"`, `"llvm/Support/Error.h"`, `"llvm/Testing/Support/Error.h"`, `"gmock/gmock.h"`, `"gtest/gtest.h"`, `<optional>`

Build-level dependencies visible from this file are: No CMake targets declared in this source file.

## Integration Points
Protects C++ symbol lookup, breakpoint resolution, expression parsing, and alternate ABI name matching.

The integration boundary is the public or plugin-internal LLDB API named above, not unrelated project code. This report intentionally stays within the listed source file and its directly included/tested contracts.

## Risks
C++ name grammar is broad; adding support for new ABI spellings can affect old edge cases. Exact string parsing around templates, operators, and qualifiers is fragile.

When changing nearby implementation code, preserve the observable contracts asserted here before broadening the tests. Platform gates and fixture staging are part of the contract where present.

## Test/Build Signals
Built by `LanguageCPlusPlusTests`; failures usually reflect C++ name parser or mangling-substitution behavior changes.

Primary verification signal from this file: `CPlusPlusLanguage.MethodNameParsing`, `CPlusPlusLanguage.InvalidMethodNameParsing`, `CPlusPlusLanguage.ContainsPath`, `CPlusPlusLanguage.ExtractContextAndIdentifier`, `CPlusPlusLanguage.GenerateAlternateFunctionManglings`, `CPlusPlusLanguage.CPlusPlusNameParser`, `CPlusPlusLanguage.DoesNotMatchCxx`, `CPlusPlusLanguage.MatchesCxx`, `ManglingSubstitutorTestFixture.Type`, `ManglingSubstitutorStructorTestFixture.Structors`, `CPlusPlusLanguage.ManglingSubstitutor_StructorAlias`. In the LLDB tree these tests are normally exercised through the corresponding `add_lldb_unittest` target rather than by compiling the file standalone.
