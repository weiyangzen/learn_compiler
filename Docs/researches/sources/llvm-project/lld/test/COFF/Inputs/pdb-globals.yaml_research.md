# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-globals.yaml

## Purpose
Large COFF YAML object with rich debug and symbol content for testing PDB global/public symbol emission. It includes functions, globals, TLS, constants, and addrsig data.

## Important APIs/Data Structures
Important sections include `.text`, data/TLS-related sections, `.drectve`, `.debug$S`, `.debug$T`, and `.llvm_addrsig`. Key symbols include `?GlobalFunc@@YAHXZ`, `_main`, `?LocalFunc@@YAHXZ`, `?GlobalVar@@3PBHB`, `__tls_index`, `__tls_array`, `?GlobalTLS@@3HA`, `_StaticTLS`, `?__purecall@@3PAXA`, and `_ConstantVar`.

## Control Flow
yaml2obj emits the object; lld links it and converts CodeView/debug symbols into PDB global and public streams while applying normal COFF symbol visibility and TLS handling.

## Dependencies
Depends on COFF YAML, CodeView records, PDB global/public stream generation, TLS symbol handling, and address-significance parsing.

## Integration Points
Central input for PDB globals tests that inspect which external, static, TLS, and constant symbols are visible in PDB streams.

## Risks
Large debug/type sections are fragile. Changing storage classes or section numbers can move symbols between publics/globals or make checks misleading.

## Test/Build Signals
Expected signals are successful link/PDB generation and PDB dump output containing the intended global/public/TLS/constant symbols with correct classifications.

