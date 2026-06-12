# Research: sources/gcc/libstdc++-v3/include/pstl/LICENSE.txt

## Purpose
This file records the licensing terms for the PSTL code imported into libstdc++, primarily the LLVM Project Apache 2.0 license with LLVM exceptions, plus notes about legacy dual-licensed LLVM material and third-party code handling.

## Important APIs/Data Structures
- No programmatic APIs or data structures.
- The substantive structures are legal regimes:
  - Apache License 2.0
  - LLVM Exceptions
  - guidance for third-party subtrees
  - legacy University of Illinois/NCSA and MIT dual-license text

## Control Flow
There is no executable control flow. The document is organized in sections:
1. Main LLVM licensing terms.
2. LLVM-specific exceptions around embedded object code and GPLv2 combination issues.
3. Rules for third-party code identification.
4. Legacy license text for older included material.

## Dependencies
- Depends only on the existence of PSTL source files that are shipped under these terms.
- Operationally, downstream packaging and redistribution processes depend on it for compliance.

## Integration Points
- Relevant to every PSTL header in this subtree, including `algorithm_fwd.h`.
- Informs distributors, downstream integrators, and compliance tooling about notice retention and redistribution requirements.

## Risks
- Mixing multiple license regimes in one subtree increases compliance complexity.
- The LLVM exceptions and legacy-license sections need to remain aligned with the actual provenance of included files.
- If source provenance changes without updating this file, redistribution risk increases.

## Test/Build Signals
- Not a build input in the compiler sense, but it is a release/compliance artifact.
- Packaging, license scanning, and source-distribution checks should treat it as authoritative for the PSTL subtree.
- Presence of both modern LLVM and legacy license text signals mixed-origin code history.
