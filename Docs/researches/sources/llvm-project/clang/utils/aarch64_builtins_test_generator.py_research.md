# Research: sources/llvm-project/clang/utils/aarch64_builtins_test_generator.py

Source group: `group-006136-80b24c39da24`
Grouped report: `Docs/researches/groups/group-006136-80b24c39da24_research.md`

## `sources/llvm-project/clang/utils/aarch64_builtins_test_generator.py`
Purpose: generates C sema tests for SVE/SME builtins from the JSON manifest emitted by `SveEmitter.cpp`.

Important symbols/configuration:
- `Mode` chooses `arm_sve.h` vs `arm_sme.h`.
- `BuiltinContext` groups builtins by `guard`, `streaming_guard`, and `flags`.
- `parse_builtin_declaration()` extracts function name and parameter types from manifest strings like `svint16_t foo(...);`.
- `LITERAL_TYPES_MAP` supplies legal literal arguments for imm-check pseudo-types and enums.
- `expand_feature_guard()` parses the limited guard grammar: `,` as AND, `|` as OR, parentheses only for OR groups.
- `emit_streaming_guard_run_lines()` and `emit_streaming_guard_function()` build `// RUN:` lines and annotated call sites for expected diagnostics.
- Only `--gen-streaming-guard-tests` is implemented; other generation modes error out.

Dependencies/integration:
- Consumes the JSON schema produced by `createBuiltinsJSON()`.
- Emits lit-style `.c` files with `%clang_cc1`, AArch64 triple, and `arm_sve.h`/`arm_sme.h` includes.

Risks:
- Declaration parsing is intentionally narrow; unusual declarators would break `FUNC_RE`.
- Guard parsing is not a full expression parser; it assumes the specific serialization format emitted by the backend.
- `make_arg_for_type()` only understands a curated set of literal/immediate pseudo-types.
- If the JSON emitter changes parameter spelling or flag vocabulary, this script must change in lockstep.

Study notes:
- The script’s most important contract is with JSON `"builtin"` strings and flag names like `streaming-only`, `feature-dependent`, `requires-za`, `requires-zt`.
- Good place to study how streaming/non-streaming diagnostics are expected to behave in Clang Sema.
