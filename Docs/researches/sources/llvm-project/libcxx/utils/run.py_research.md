# Research: sources/llvm-project/libcxx/utils/run.py

## Purpose
Local libc++ test executor that optionally codesigns generated test executables, sets a controlled environment, runs the command in the requested execution directory, and returns the program status.

## Important APIs/Data Structures
The single `main()` CLI accepts `--execdir`, `--codesign_identity`, `--env`, `--prepend_env`, and a command. Test executables are identified by existing arguments ending in `.tmp.exe`.

## Control Flow
The command line is parsed, matching test executables are codesigned if requested, environment assignments are split into a dictionary, prepended variables are combined with host values, Windows-only `COMSPEC` and `TEMP` are preserved, and `subprocess.call` executes the command with `cwd=args.execdir`.

## Dependencies
Uses Python `argparse`, `os`, `platform`, and `subprocess`. Optional codesigning depends on Apple's `codesign` tool.

## Integration Points
Used as the default `%{executor}` in `params.py` and lit test substitutions. It shares the executor contract with remote and QEMU executors.

## Risks
The environment is intentionally minimal; missing inherited variables can break tests that implicitly rely on them. Environment strings must contain `=`. Codesign detection is based on filename convention.

## Test/Build Signals
Return code is the child process return code. Codesign failures raise through `check_call`.
