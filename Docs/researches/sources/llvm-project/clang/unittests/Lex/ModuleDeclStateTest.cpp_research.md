# Research: sources/llvm-project/clang/unittests/Lex/ModuleDeclStateTest.cpp

Source group: `group-006125-0a09cce09b5c`
Grouped report: `Docs/researches/groups/group-006125-0a09cce09b5c_research.md`

## `sources/llvm-project/clang/unittests/Lex/ModuleDeclStateTest.cpp`
- Purpose: verifies `Preprocessor` module-state tracking for C++20 named modules and mixed import forms.
- Important symbols: `CheckNamedModuleImportingCB` (`PPCallbacks::moduleImport`), `ModuleDeclStateTest::getPreprocessor`, `preprocess`.
- Key coverage: `isInNamedModule`, `isInNamedInterfaceUnit`, `isInImplementationUnit`, `getNamedModuleName`, `isImportingCXXNamedModules`; cases include interface units, implementation units, partitions, global module fragment, normal TUs, Objective-C `@import`, and mixed import syntax.
- Dependencies: `Preprocessor`, `PPCallbacks`, `HeaderSearch`, `LangOptions::setLangDefaults`, `Language::{CXX, ObjCXX}`.
- Integration role: ensures preprocessing state used by module parsing/callback consumers is correct before semantic processing.
- Risks/study notes: callback only expects named-module imports (`Imported == nullptr` asserted here); the fixture mutates `LangOpts` based on language mode, so extending coverage likely needs care around module flags and search configuration.
