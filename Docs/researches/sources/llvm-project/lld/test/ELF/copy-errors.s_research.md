# Research: sources/llvm-project/lld/test/ELF/copy-errors.s

## Purpose
Validates errors and `--noinhibit-exec` warnings for relocations that cannot be satisfied through preemption or copy relocations.

## Important APIs/Data Structures
Uses hand-encoded `R_X86_64_PC32`-style call relocations to shared-object symbols `bar` and `zed` from `Inputs/protected-shared.s`.

## Control Flow
The shared object is built, then a normal executable link must fail with two diagnostics. A second link with `--noinhibit-exec` emits equivalent warnings and still writes an output.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, and `FileCheck`; companion input is `Inputs/protected-shared.s`.

## Integration Points
Covers protected/preemptible symbol checks, copy-relocation rejection, relocation diagnostics, and error-to-warning downgrade under `--noinhibit-exec`.

## Risks
Incorrectly allowing these relocations can produce text relocations or invalid calls to non-preemptible DSO definitions.

## Test/Build Signals
Normal link errors mention `cannot preempt symbol: bar` and `R_X86_64_PC32` against `zed`; `--noinhibit-exec` produces matching warnings.
