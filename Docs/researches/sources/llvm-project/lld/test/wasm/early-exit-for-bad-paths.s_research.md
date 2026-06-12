# Research: sources/llvm-project/lld/test/wasm/early-exit-for-bad-paths.s

## Purpose
This file is a WebAssembly lld driver diagnostic regression test. Its focus is `early exit for bad paths` and it records expected linker/compiler behavior directly in lit `RUN:` and `FileCheck` directives. Local comments describe: We should exit before doing the actual link. If an undefined symbol error is discovered we haven't bailed out early as expected.

## Important APIs/Data Structures
- Symbols/functions/globals under test include `undefined_symbol`, `_start`.
- Important wasm assembly directives include `.functype undefined_symbol () -> ()`, `.functype _start () -> ()`.
- FileCheck namespaces/prefixes include `NO-DIR-OUTPUT`, `DIR-IS-OUTPUT`, `NO-DIR-MAP`, `DIR-IS-MAP`, `CHECK-NOT`, `ROOT`.

## Control Flow
- The lit flow has 1 setup step(s) that assemble, lower, archive, or prepare temporary inputs.
- It then executes 5 wasm linker step(s), often varying flags to compare behavior or diagnostics.
- Finally, 5 inspection/check step(s) validate yaml structure, symbol tables, relocations, exports, or stderr text.
- Failure paths are part of the intended control flow where `not` wraps commands expected to reject malformed or unsupported input.

## Dependencies
- Tool dependencies: `llvm-mc`, `not`, `wasm-ld`, `FileCheck`.

## Integration Points
- Integrates with LLVM lit by encoding compile/link/check steps in comments or by serving as an input fixture for such steps.
- Tools exercised: `llvm-mc`, `not`, `wasm-ld`, `FileCheck`. The linker path is driven by 5 `wasm-ld` invocation(s), with notable flags `-o`, `-Map=does_not_exist/output`, `-Map=%s/dir_is_a_file`, `-check-prefixes=ROOT,CHECK`. 1 setup command(s) build wasm object or bitcode inputs before linking. 5 command(s) inspect the output with yaml, symbol, text, or diagnostic checks. It includes negative coverage for expected failures or diagnostics.
- Integrates specifically with lld WebAssembly behavior: symbol resolution, imports/exports, wasm sections, relocations, data layout, dynamic linking, or LTO depending on the fixture focus.

## Risks
- Undefined and weak-symbol behavior is easy to regress because diagnostics, stubs, and GC reachability depend on symbol resolution details.
- This report intentionally did not inspect unlisted fixtures or implementation files, so dependencies outside the work item are identified only from literal references in this source file.

## Test/Build Signals
- `llvm-lit` runs this file through 10 `RUN:` directive(s).
- Passing requires FileCheck prefixes in the file to match emitted yaml, symbols, diagnostics, or disassembly exactly enough for the selected prefixes.
- Negative test commands must fail with the expected diagnostic text.
- The file must remain valid WebAssembly assembly for `llvm-mc` with the target features requested by the RUN lines.
