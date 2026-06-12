# Research: sources/llvm-project/clang-tools-extra/clangd/test/Inputs/symbols.test.yaml

## Purpose

Provides serialized symbol fixture data for clangd index tests.

## Important APIs and Data Structures

The YAML entries describe symbols, IDs, names, scopes, locations, or metadata expected by serialization/index tests.

## Control Flow

Tests load the YAML, deserialize symbols, and compare index behavior against known fixture content.

## Dependencies

Depends on clangd's YAML symbol serialization schema.

## Integration Points

Integrated with index serialization and symbol loading tests.

## Risks

Schema drift requires updating this fixture; otherwise tests fail due to missing or renamed fields.

## Test and Build Signals

Signals are index tests that deserialize the YAML and observe expected symbol records.
