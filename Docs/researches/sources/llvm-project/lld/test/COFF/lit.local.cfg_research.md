# Research: sources/llvm-project/lld/test/COFF/lit.local.cfg

## Purpose
Defines the COFF test-directory lit environment by setting `LLD_IN_TEST`, so tests in this directory run with the expected in-test diagnostics mode.

## Important APIs and Data Structures
- COFF/PE sections or records referenced include `.environment`.

## Control Flow
- There are no RUN lines; the file is consumed by lit as local configuration rather than as an executable test script.

## Dependencies
- Tool dependencies named by this file: `env`.
- The test depends on the `LLD_IN_TEST` environment convention to expose deterministic test diagnostics or fatal-error behavior.

## Integration Points
- Integrates with the COFF lld regression suite through lit substitutions, temporary artifacts, and FileCheck-based output validation.

## Risks
- The main risk is accidental drift between the focused lit scenario and the COFF driver behavior it is intended to lock down.

## Test and Build Signals
- There are no RUN directives because the file contributes lit configuration rather than a standalone test command pipeline.
- There are no FileCheck lines in the file; success is determined by lit configuration side effects or command exit status in dependent tests.
