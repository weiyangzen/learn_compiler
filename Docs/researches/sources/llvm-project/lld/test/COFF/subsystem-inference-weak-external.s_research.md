# Research: sources/llvm-project/lld/test/COFF/subsystem-inference-weak-external.s

## Purpose
Ensures weak externals participate in subsystem inference for MSVC COFF links.

## Important APIs/Data Structures
`split-file`, `llvm-mc`, `lld-link`, `llvm-readobj --file-headers`, `.weak`, CUI/GUI entry aliases, and PE subsystem fields.

## Control Flow
The file splits into console and GUI assembly cases, assembles each, links without explicit subsystem, and checks the inferred header value.

## Dependencies
Depends on weak external resolution, entry-point recognition, and subsystem inference heuristics.

## Integration Points
Covers startup selection where the apparent entry symbol may be reached through a weak alias rather than a strong definition.

## Risks
Ignoring weak externals can infer the wrong subsystem for programs relying on MSVC startup alias patterns.

## Test/Build Signals
The CUI case must report `IMAGE_SUBSYSTEM_WINDOWS_CUI`; the GUI case must report `IMAGE_SUBSYSTEM_WINDOWS_GUI`.
