# Research: sources/llvm-project/lld/test/Unit/lit.cfg.py

## Purpose
This lit configuration file sets up lld test discovery and execution. It mutates the shared `config` object with test format, suffixes, substitutions, feature flags, tool paths, and environment handling for the suite.

## Important APIs/Data Structures
- Commands/substitutions: rm, cat, sed, env.
- Symbols/directives/data keys: import os, import subprocess, import lit.formats.

## Control Flow
lit imports the file during discovery, evaluates configuration statements top to bottom, registers substitutions/features, and then individual tests use that configured environment.

## Dependencies
- Tooling: rm, cat, sed, env.
- Python standard library imports and hard-coded object-format assumptions drive behavior.

## Integration Points
This is shared infrastructure: a substitution or feature change can alter many tests outside this individual path, including Mach-O, wasm, and unit test invocations.

## Risks
- As a fixture, small symbol/section/signature edits can break parent tests that rely on exact names and metadata.
- The helper can become stale if generated fixture assumptions drift from current object-format behavior.

## Test/Build Signals
- Validated indirectly by parent lit tests that consume this fixture.
- No local FileCheck lines were found; pass/fail evidence comes from parent tests or script execution.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.
- lit discovery itself validates syntax and substitution setup before tests execute.

## Local Evidence
- File length: 48 lines.
- Command summary: No local RUN directives; this file is consumed as a fixture/configuration artifact.
- Representative symbols/data:
  - `import os`
  - `import subprocess`
  - `import lit.formats`
- Representative checks:
  - No local FileCheck lines were found.
