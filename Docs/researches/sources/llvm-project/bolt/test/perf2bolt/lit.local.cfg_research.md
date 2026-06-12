# Research: sources/llvm-project/bolt/test/perf2bolt/lit.local.cfg

## Purpose
This local lit configuration scopes perf2bolt tests to platforms and build configurations that can support them.

## Important APIs and Data Structures
It uses lit `config` feature checks, typically around Linux/perf availability inherited from the parent configuration.

## Control Flow
When lit enters the perf2bolt directory, this file can mark tests unsupported if prerequisites are missing.

## Dependencies
It depends on the top-level BOLT lit configuration for available features and tool substitutions such as `perf2bolt`.

## Integration Points
It integrates perf2bolt-specific tests into the broader BOLT suite without forcing unsupported hosts to fail.

## Risks
Overly broad skips reduce coverage, while overly narrow skips cause environment-specific failures.

## Test/Build Signals
Signals are lit selection results for perf2bolt tests and absence of unresolved tool errors.
