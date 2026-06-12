# Research: sources/llvm-project/flang/lib/Frontend/CodeGenOptions.cpp

## Purpose

`CodeGenOptions.cpp` initializes Flang frontend code generation options and parses textual code-model names into LLVM code model enum values. It is a small bridge between generated option definitions and LLVM target machine setup.

## Important APIs and Data Structures

- `CodeGenOptions::CodeGenOptions()` initializes all options from `flang/Frontend/CodeGenOptions.def`.
- `CODEGENOPT` entries are assigned directly to their default values.
- `ENUM_CODEGENOPT` entries call their generated `set<Name>()` setter with the default.
- `getCodeModel(llvm::StringRef)` maps strings to `llvm::CodeModel::Model`.

## Control Flow

Construction expands `CodeGenOptions.def` twice through the `CODEGENOPT` and `ENUM_CODEGENOPT` macros in the local context, assigning every generated field exactly once. `getCodeModel()` uses `llvm::StringSwitch` to recognize `tiny`, `small`, `kernel`, `medium`, and `large`, returning `std::nullopt` for unrecognized strings.

## Dependencies

This file depends on `flang/Frontend/CodeGenOptions.h`, the generated/maintained `CodeGenOptions.def` option list, LLVM string utilities and code model definitions exposed through the header, and standard optional support.

## Integration Points

`CompilerInvocation` populates `CodeGenOptions` from driver/frontend arguments, while `CompilerInstance::setUpTargetMachine()` calls `getCodeModel()` and reads options such as optimization level, relocation model, vector library, integrated assembler, and large-data threshold.

## Risks

Defaults are controlled by `CodeGenOptions.def`, so adding an option there without matching generated accessors or expected defaults can break construction. `getCodeModel()` silently returns `nullopt` for invalid strings; callers need to validate diagnostics elsewhere. String values must remain aligned with driver option spelling and LLVM's supported code models.

## Test and Build Signals

Build signals are successful compilation of `flangFrontend` after option definition changes. Behavioral signals include default codegen option values matching driver expectations and target machine creation honoring valid `-mcmodel=` values while rejecting or diagnosing invalid values through the invocation layer.
