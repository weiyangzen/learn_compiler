# Research: sources/llvm-project/lldb/include/lldb/Interpreter/OptionValues.h

## Purpose
Collects the concrete `OptionValue` subclass headers into one convenience include.

## Important APIs/Data Structures
This header does not define new classes; it includes `OptionValueArch`, `Args`, `Array`, `Boolean`, `Char`, `Dictionary`, `Enumeration`, file-related values, format values, language, path mappings, properties, regex, signed/unsigned integers, string, and UUID.

## Control Flow
Including this header gives a compilation unit access to the full option-value family. Control flow remains in the concrete included headers and their implementations.

## Dependencies
Depends on every listed concrete `OptionValue*` header in the interpreter option-value family.

## Integration Points
Used by code that needs to construct or inspect multiple option-value types without managing each include separately.

## Risks
Convenience includes can increase rebuild fanout and hide missing direct dependencies. Adding a new option-value type may require updating this aggregator for users that expect complete coverage.

## Test/Build Signals
Build signals are include hygiene and successful compilation of clients that rely on this umbrella header; there is no standalone runtime behavior.
