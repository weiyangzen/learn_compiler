# Research: sources/llvm-project/cross-project-tests/amdgpu/lit.local.cfg

## Purpose
Local lit gate for AMDGPU cross-project tests.

## Important APIs/Data Structures
Uses `config.unsupported` based on inherited feature state.

## Control Flow
Lit reads this local config when entering the AMDGPU directory and marks tests unsupported under the encoded condition.

## Dependencies
Depends on lit config and parent-suite feature definitions.

## Integration Points
Controls AMDGPU-specific test participation within cross-project tests.

## Risks
A tiny local config has directory-wide effect, so conditions must be precise.

## Test/Build Signals
Test signal is lit skipping or enabling the AMDGPU directory.
