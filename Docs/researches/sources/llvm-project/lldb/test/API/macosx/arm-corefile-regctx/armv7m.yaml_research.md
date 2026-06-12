# Research: sources/llvm-project/lldb/test/API/macosx/arm-corefile-regctx/armv7m.yaml

## Purpose
Synthetic fixture data for Mach-O ARM corefile register contexts, consumed by LLDB test helpers to build or load a corefile-like artifact.

## Important APIs/Data Structures
File size: 36 lines. Make targets/rules: cpu, threads, memory-regions YAML top-level keys: cpu, threads, memory-regions.

## Control Flow
The fixture is declarative: helper tooling reads the CPU, thread regsets, exception fields, and optional memory regions, then materializes a corefile-like input for LLDB to load.

## Dependencies
LLDB Python/SB API or command interpreter; Darwin/macOS platform behavior.

## Integration Points
Same-directory listed companions: TestArmMachoCorefileRegctx.py, arm64.yaml. It provides symbols, source markers, register/memory state, packaging inputs, or generated artifacts that the associated test driver consumes.

## Risks
corefile register/memory fixtures must stay synchronized with expected values.

## Test/Build Signals
helper conversion to a loadable corefile and matching register/memory assertions.
