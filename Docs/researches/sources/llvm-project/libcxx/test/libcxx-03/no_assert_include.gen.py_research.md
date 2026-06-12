# Research: sources/llvm-project/libcxx/test/libcxx-03/no_assert_include.gen.py

## Purpose
This file generates tests ensuring standard headers do not implicitly include `cassert` or `assert.h`. It belongs to the libc++ test-suite infrastructure portion of the requested subset.

Source intent cues:
- Ensure that none of the standard C++ headers implicitly include cassert or
- assert.h (because assert() is implemented as a macro).

## Important APIs/Data Structures
- local functions/helpers: `print`.

Observed includes:
- `{header}`

## Control Flow
The generator imports libc++ utility modules, enumerates relevant standard headers or partitions, formats per-header test fragments, and prints/generated lit tests with embedded RUN lines.

## Dependencies
Included headers/local helpers: `{header}`.
No local lit feature directives are declared in the file.

## Integration Points
Integrates with libc++ generated-test infrastructure; the emitted tests become lit-visible coverage for headers/modules rather than a standalone library component.

## Risks
- generator output can drift when header inventories, module partitions, or trace formats change.

## Test/Build Signals
This is a Python lit/generator test: success means the script emits or validates the expected test artifacts without errors. Assertion/static assertion count observed in the source: `1`.

Lit/source directives:
- No file-local lit directives.
