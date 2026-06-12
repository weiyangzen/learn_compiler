# Research: sources/llvm-project/libcxx/test/libcxx-03/system_reserved_names.gen.py

## Purpose
This file generates tests that wrap standard headers with hostile macro definitions to ensure libc++ preserves user macros and avoids reserved-name collisions. It belongs to the libc++ test-suite infrastructure portion of the requested subset.

Source intent cues:
- Test that headers are not tripped up by the surrounding code defining various
- alphabetic macros. Also ensure that we don't swallow the definition of user
- provided macros (in other words, ensure that we push/pop correctly everywhere).
- END.

## Important APIs/Data Structures
- libc++ internal names: `__cxx03`, `__config`, `__FreeBSD__`, `__null_sentinel`, `__generic`, `__allocator`, `__bound`, `__deallocate`, `__deref`, `__format_string`.
- local functions/helpers: `print`.

Observed includes:
- `__cxx03/__config`
- `{header}`

## Control Flow
The generator imports libc++ utility modules, enumerates relevant standard headers or partitions, formats per-header test fragments, and prints/generated lit tests with embedded RUN lines.

## Dependencies
Included headers/local helpers: `__cxx03/__config`, `{header}`.
No local lit feature directives are declared in the file.

## Integration Points
Integrates with libc++ generated-test infrastructure; the emitted tests become lit-visible coverage for headers/modules rather than a standalone library component.

## Risks
- generator output can drift when header inventories, module partitions, or trace formats change.

## Test/Build Signals
This is a Python lit/generator test: success means the script emits or validates the expected test artifacts without errors. Assertion/static assertion count observed in the source: `10`.

Lit/source directives:
- No file-local lit directives.
