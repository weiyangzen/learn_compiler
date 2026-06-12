# Research: sources/llvm-project/bolt/test/lit.local.cfg

## Purpose
This local lit configuration applies directory-level constraints for the BOLT root test directory.

## Important APIs and Data Structures
It uses lit's `config` object and available feature checks. There are no runtime functions; the file controls selection and environment for adjacent tests.

## Control Flow
When lit enters the directory, this config is evaluated after the parent config and can add unsupported conditions or local options. Its decisions apply to tests in the same directory unless overridden deeper.

## Dependencies
It depends on features and substitutions established by `lit.cfg.py`.

## Integration Points
It integrates root-level BOLT tests with the global lit suite while allowing local skip logic.

## Risks
A directory-level skip or feature assumption can hide valid tests or expose invalid tests on unsupported builders.

## Test/Build Signals
Signals are visible in lit's test listing: root BOLT tests should run or skip according to the local conditions without changing RUN lines.
