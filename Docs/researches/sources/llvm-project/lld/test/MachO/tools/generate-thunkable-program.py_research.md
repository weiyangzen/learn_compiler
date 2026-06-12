# Research: sources/llvm-project/lld/test/MachO/tools/generate-thunkable-program.py

## Purpose
This Python helper supports Mach-O tests by generating branch-heavy Mach-O programs that can require thunks. It is not a linker test by itself; its functions, constants, and parsing rules encode the expected generated fixture or validation model.

## Important APIs/Data Structures
- Commands/substitutions: llvm-mc, opt, diff, rm, mkdir, cat, sed, env, python.
- Symbols/directives/data keys: import __future__.print_function, import random, import argparse, import string, import pprint.pprint, import math.factorial, import itertools.permutations, function print_here_head, function print_here_tail, function print_function_head, function print_function, function random_seed, function generate_sizes, function generate_addrs, ... .

## Control Flow
The script starts from module constants/imports, then executes helper functions from its main path or command-line options to generate assembly/program text or validate unwind records.

## Dependencies
- Tooling: llvm-mc, opt, diff, rm, mkdir, cat, sed, env, python.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.
- Python standard library imports and hard-coded object-format assumptions drive behavior.

## Integration Points
Mach-O tests integrate this helper through generated fixtures or validation steps. The script must track compact-unwind, thunk-range, or CFI assumptions used by downstream tests.

## Risks
- As a fixture, small symbol/section/signature edits can break parent tests that rely on exact names and metadata.
- The helper can become stale if generated fixture assumptions drift from current object-format behavior.

## Test/Build Signals
- Validated indirectly by parent lit tests that consume this fixture.
- No local FileCheck lines were found; pass/fail evidence comes from parent tests or script execution.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 1457 lines.
- Command summary: No local RUN directives; this file is consumed as a fixture/configuration artifact.
- Representative symbols/data:
  - `import __future__.print_function`
  - `import random`
  - `import argparse`
  - `import string`
  - `import pprint.pprint`
  - `import math.factorial`
  - `import itertools.permutations`
  - `function print_here_head`
  - `function print_here_tail`
  - `function print_function_head`
- Representative checks:
  - No local FileCheck lines were found.
