# Research: sources/llvm-project/flang/include/flang/Parser/options.h

## Purpose
Defines `Fortran::parser::Options`, the parser and prescanner configuration object used to control source form, feature handling, include/module search paths, macro predefinitions, instrumentation, provenance mapping, encoding, preprocessing output, colors, and compiler directive sentinels.

## Important APIs/Data Structures
- `Options::Predefinition` is a pair of macro name and optional replacement text.
- `isFixedForm` and `fixedFormColumns` select fixed-form parsing and column limits.
- `features` stores language-feature enablement and warning behavior.
- `searchDirectories` and `intrinsicModuleDirectories` provide lookup paths.
- `predefinitions` supplies predefined macro-like names before prescanning.
- `instrumentedParse`, `isModuleFile`, and `needProvenanceRangeToCharBlockMappings` toggle parser tracing, module-file behavior, and provenance reverse mappings.
- `encoding`, `prescanAndReformat`, `expandIncludeLinesInPreprocessedOutput`, `showColors`, and `compilerDirectiveSentinels` control source decoding and preprocessed output behavior.

## Control Flow
- This header only declares a configuration aggregate with defaults; parser setup code populates it before prescanning and parsing.
- Downstream parser and prescanner components branch on these fields to decide source form, diagnostics, preprocessing output, search behavior, and instrumentation.
- Defaults favor free-form UTF-8 source, standard fixed-form width of 72 when fixed form is enabled, include expansion in preprocessed output, and no instrumentation.

## Dependencies
- Depends on `characters.h` for `Encoding`.
- Depends on `flang/Support/Fortran-features.h` for language feature controls.
- Uses standard `std::string`, `std::vector`, and `std::optional`.

## Integration Points
- Consumed by parser driver setup, prescanning, include/module resolution, diagnostics, and instrumentation paths.
- `isModuleFile` interacts with warning emission in `Messages::Warn()` and `ContextualMessages::Warn()`.
- `instrumentedParse` connects command-line or driver settings to `ParsingLog` use through `UserState`.

## Risks
- As a public aggregate, adding fields can require updates in driver initialization, tests, serialization-like code, and option translation layers.
- Defaults define important behavior; changing them can affect command-line compatibility or diagnostic output.
- Search-directory and predefinition ordering can be semantically significant and should be preserved by callers.

## Test/Build Signals
- Build signals include all parser driver code compiling against the aggregate fields.
- Tests should cover fixed/free form selection, feature warning control, include/module search path behavior, predefinitions, instrumentation enablement, provenance mapping requests, preprocessing output flags, encoding selection, and colorized diagnostics.
