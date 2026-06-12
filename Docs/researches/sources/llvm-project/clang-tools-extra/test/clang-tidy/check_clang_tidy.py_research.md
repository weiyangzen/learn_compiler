# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/check_clang_tidy.py

## Purpose
This Python helper is the lit-facing harness for clang-tidy checker tests. It runs clang-tidy in fix mode, derives FileCheck prefixes from the test file, manages temporary sources and headers, and validates diagnostics or rewrites.

## Important APIs/Data Structures
- Key declarations: class represents, class MessagePrefix, class CheckRunner
- Main classes/functions: MessagePrefix, CheckRunner, write_file, try_run.
- Important state: check suffixes, header remapping, clang-tidy extra args, clang extra args, exported fixes, and CHECK prefix discovery.


## Control Flow
- Lit executes 2 RUN command(s): %check_clang_tidy %s llvm-include-order %t -- -- -isystem %S/Inputs; %check_clang_tidy %s llvm-include-order --export-fixes=fixes.yaml %t -std=c++20
- The script parses arguments, copies or rewrites the input into a temporary file, runs clang-tidy for each requested standard, then runs FileCheck over diagnostics and fixed source text.


## Dependencies
- Uses the check_clang_tidy.py harness through the %check_clang_tidy lit substitution.
- Depends on sibling Inputs fixtures from the provided clang-tools-extra test subtree.
- Python dependencies are standard library modules: argparse, os, pathlib, platform, re, subprocess, sys, collections, and typing.


## Integration Points
- Integrated into the LLVM lit suite as a standalone clang-tidy test file.
- The RUN lines define the build/test contract and temporary-file layout.
- CHECK-FIXES lines connect this source to clang-tidy automatic-fix validation.
- CHECK-MESSAGES lines connect this source to clang-tidy diagnostic validation.


## Risks
- RUN-line substitutions and temporary paths are fragile if lit variables or tool output paths change.


## Test/Build Signals
- Primary signal is successful execution of the inline RUN pipeline under llvm-lit.
- Expected clang-tidy signals include CHECK-MESSAGES/CHECK-NOTES diagnostics and CHECK-FIXES rewritten source validation.
- Useful validation is running representative clang-tidy tests that cover diagnostics, fixes, check suffixes, header checks, and multi-standard execution.
- File size signal: 558 source line(s), useful for spotting accidental truncation in future edits.

