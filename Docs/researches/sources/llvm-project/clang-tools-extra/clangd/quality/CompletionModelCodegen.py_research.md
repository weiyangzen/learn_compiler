# Research: sources/llvm-project/clang-tools-extra/clangd/quality/CompletionModelCodegen.py

## Purpose
This Python script generates C++ inference code for clangd's code-completion decision forest model. It reads model JSON and feature schema JSON, then emits a header and source file implementing an example class and `Evaluate` function.

## Important APIs/Data Structures
`CppClass` parses namespace-qualified class names. `gen_header_code` emits the feature container class with setters/getters and `OrderEncode`. `gen_cpp_code` emits includes, enum using declarations, `OrderEncode`, per-tree evaluators, and the top-level `Evaluate`. `tree`, `node`, `boost_node`, `if_greater_node`, and `if_member_node` generate goto-based decision-tree code. `order_encode` mirrors the generated float ordering transform.

## Control Flow
`main` parses `--filename`, `--output_dir`, `--model`, and `--cpp_class`, loads `features.json` and `forest.json`, then writes `<filename>.cpp` and `<filename>.h`. Trees are emitted in preorder with false branches falling through and true branches reached by labels.

## Dependencies
The script uses Python `argparse`, `json`, and `struct`. Generated C++ depends on `<cstring>`, `<limits>`, `llvm/ADT/bit.h`, `llvm/Support/Compiler.h`, and headers named by enum features.

## Integration Points
`CompletionModel.cmake` invokes this script during the build. The generated class exposes feature setters used by clangd completion ranking code, and `Evaluate` returns the model score.

## Risks
The generator assumes only `NUMBER` and `ENUM` feature kinds and only `boost`, `if_greater`, and `if_member` operations. Generated enum setters use `1LL << V`, so enum values must fit the 64-bit bitset. The generated `OrderEncode` redundantly uses `llvm::bit_cast` and `memcpy`; behavior depends on IEEE 754 floats.

## Test/Build Signals
Tests should generate from representative model JSON, compile the result, compare Python and C++ float order encodings, and verify scores for known examples against a reference evaluator.
