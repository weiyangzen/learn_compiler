# Research: sources/llvm-project/clang-tools-extra/clangd/quality/CompletionModel.cmake

## Purpose
This CMake helper defines how clangd's code-completion decision forest model is converted into generated C++ runtime files during the build.

## Important APIs/Data Structures
It sets `CLANGD_COMPLETION_MODEL_COMPILER` to `CompletionModelCodegen.py` and defines `gen_decision_forest(model filename cpp_class)`. The function computes generated header and source paths, creates an `add_custom_command`, marks outputs as generated, and suppresses unused-label warnings for the generated source.

## Control Flow
When invoked by a parent CMake file, the function runs Python with `--model`, `--output_dir`, `--filename`, and `--cpp_class`. The command depends on the generator script plus `${model}/forest.json` and `${model}/features.json`, then emits `${filename}.h` and `${filename}.cpp` into the binary directory.

## Dependencies
It depends on `Python3_EXECUTABLE`, the local Python generator, model JSON files, and compiler-specific source-file properties.

## Integration Points
This is the build-system bridge between the trained completion model assets and clangd's compiled completion-quality code. Generated files are later included or linked by clangd quality/completion targets.

## Risks
The custom command assumes `forest.json` exists beside `features.json`; missing or stale model inputs will break generation. Warning suppression differs between MSVC and non-MSVC compilers and is narrowly focused on unused labels from generated goto code.

## Test/Build Signals
The main signal is that CMake regenerates outputs when the generator or model JSON changes. Build tests should verify generated files compile across supported compilers.
