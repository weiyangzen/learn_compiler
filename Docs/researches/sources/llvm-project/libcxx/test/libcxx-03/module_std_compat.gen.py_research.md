# Research: sources/llvm-project/libcxx/test/libcxx-03/module_std_compat.gen.py

## Purpose
This file generates module conformance tests comparing exported declarations from standard library headers, partitions, and the `std.compat` module. It belongs to the libc++ test-suite infrastructure portion of the requested subset.

Source intent cues:
- Test that all named declarations with external linkage match the
- exported declarations in their associated module partition.
- Then it tests the sum of the exported declarations in the module
- partitions matches the export of the std.compat module.
- Note the test of the std.compat module requires all partitions to be tested
- first. Since lit tests have no dependencies, this means the test needs

## Important APIs/Data Structures
- local functions/helpers: `print`.

Observed includes:
- None directly declared in this source.

## Control Flow
The generator imports libc++ utility modules, enumerates relevant standard headers or partitions, formats per-header test fragments, and prints/generated lit tests with embedded RUN lines.

## Dependencies
No C/C++ include directives are present; dependencies are Python/lit objects available in the lit execution environment.
No local lit feature directives are declared in the file.

## Integration Points
Integrates with libc++ generated-test infrastructure; the emitted tests become lit-visible coverage for headers/modules rather than a standalone library component.

## Risks
- generator output can drift when header inventories, module partitions, or trace formats change.

## Test/Build Signals
This is a Python lit/generator test: success means the script emits or validates the expected test artifacts without errors. Assertion/static assertion count observed in the source: `0`.

Lit/source directives:
- No file-local lit directives.
