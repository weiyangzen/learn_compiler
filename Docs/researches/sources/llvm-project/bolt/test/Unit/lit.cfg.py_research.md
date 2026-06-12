# Research: sources/llvm-project/bolt/test/Unit/lit.cfg.py

## Purpose
- -*- Python -*- Configuration file for the 'lit' test runner.
- In this subset it represents `BOLT unit-test configuration` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- The file intentionally exposes a small fixture surface and has no broad library API.

## Control Flow
- The file is a passive input fixture; control flow is supplied by tests that compile, assemble, or read it.

## Dependencies
- No direct external dependency is declared in this file; consumers inherit the BOLT lit environment.

## Integration Points
- Belongs to BOLT unit-test configuration.

## Risks
- Configuration changes can silently skip or over-enable broad groups of tests.

## Test/Build Signals
- Source size: 22 lines, 637 bytes.
- No local CHECK directives were found.
