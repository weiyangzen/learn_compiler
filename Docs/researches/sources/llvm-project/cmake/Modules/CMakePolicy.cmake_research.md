# Research: sources/llvm-project/cmake/Modules/CMakePolicy.cmake

## Purpose
This shared CMake module centralizes LLVM project policy settings for newer CMake versions. It opts into selected `NEW` behavior only when the running CMake knows the policy.

## Important APIs/data structures
- Uses `if(POLICY ...)` guards for `CMP0141`, `CMP0144`, `CMP0147`, `CMP0156`, nested `CMP0179`, and `CMP0182`.
- Uses `cmake_policy(SET ... NEW)` to enable the behavior.

## Control flow
- The file is evaluated during configure.
- Each policy is checked independently, except `CMP0179`, which is only considered when `CMP0156` exists and has been set to `NEW`.
- No variables are returned; the side effect is CMake policy state in the including scope when included with `NO_POLICY_SCOPE`.

## Dependencies
- Depends on the active CMake version and policy availability.
- Comments document the policy reasons: MSVC debug format, uppercase package roots, Visual Studio custom command parallelism, linker de-duplication, and AIX shared-library archive behavior.

## Integration points
- Included by LLVM subprojects such as compiler-rt early in configuration.
- Affects global configure and generation behavior for find_package, link lines, Visual Studio generators, MSVC debug flags, and AIX archives.

## Risks
- Policy changes can alter generated build systems across all LLVM projects.
- Inclusion scope matters; including without `NO_POLICY_SCOPE` would limit the intended effect.
- Future CMake versions can add interactions with these policies, especially link-line de-duplication.

## Test/build signals
- Configure signal: no unknown-policy errors on older CMake because every policy is guarded.
- Build signal: fewer duplicate-library warnings and correct platform-specific generator behavior on supported CMake versions.
