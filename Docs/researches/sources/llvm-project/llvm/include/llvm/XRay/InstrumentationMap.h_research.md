# Research: sources/llvm-project/llvm/include/llvm/XRay/InstrumentationMap.h

Source group: `group-006249-48c7769b0371`
Grouped report: `Docs/researches/groups/group-006249-48c7769b0371_research.md`

## `sources/llvm-project/llvm/include/llvm/XRay/InstrumentationMap.h`
This header defines the public interface for loading and querying XRay instrumentation sled metadata from binaries or YAML. Core types are `SledEntry`, YAML-facing `YAMLXRaySledEntry`, and `InstrumentationMap`, which stores raw sleds plus bidirectional maps between computed function IDs and addresses. Dependencies are LLVM `StringRef`, `Expected`, YAML traits, and STL containers; YAML enum/mapping specializations serialize sled kinds such as `ENTRY`, `EXIT`, `TAIL`, `LOG_ARGS_ENTER`, and `CUSTOM_EVENT`. Risks/study notes: implementation is elsewhere, so only API-level guarantees are visible; `getFunctionAddresses()` is non-const in signature style but returns a const ref, and correctness depends on loader keeping `Sleds`, `FunctionAddresses`, and `FunctionIds` consistent.
