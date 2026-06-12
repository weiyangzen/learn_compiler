# Research: sources/llvm-project/lld/test/COFF/Inputs/machine-x64.yaml

## Purpose
Minimal AMD64 COFF object defining `main`. It is used to test machine-type inference and compatibility for x64 inputs.

## Important APIs/Data Structures
Uses `header.Machine: IMAGE_FILE_MACHINE_AMD64`, one `.text` section, static section symbol `.text`, and external `main`.

## Control Flow
yaml2obj creates the object; lld reads its machine type and sets or validates the link target as AMD64, with `main` available as a normal symbol.

## Dependencies
Depends on COFF machine-type parsing and lld machine compatibility checks.

## Integration Points
Often paired with `machine-x86.yaml` in tests for mixed-machine diagnostics or `/machine` option behavior.

## Risks
Changing `main` decoration or machine field changes the test's architecture signal.

## Test/Build Signals
Expected checks show x64 accepted for AMD64 links and rejected or diagnosed when mixed with incompatible machine types.

