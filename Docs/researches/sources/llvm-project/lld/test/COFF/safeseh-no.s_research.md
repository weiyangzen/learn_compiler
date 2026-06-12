# Research: sources/llvm-project/lld/test/COFF/safeseh-no.s

## Purpose
Validates `/safeseh` compatibility diagnostics and the `/safeseh:no` and `-lldmingw` opt-out behavior for x86 objects marked unsafe.

## Important APIs/Data Structures
`llvm-mc`, `lld-link -safeseh`, `-safeseh:no`, `-lldmingw`, `llvm-readobj --file-headers --coff-load-config`, `.sxdata`, and load-config SEH fields.

## Control Flow
An object explicitly marked incompatible with SafeSEH is linked in several modes. SafeSEH default and explicit modes must fail, while disabled modes produce an executable whose headers and load config show no SafeSEH table.

## Dependencies
Uses i686 COFF object flags, `.sxdata`, PE DLL characteristics, and load-config serialization.

## Integration Points
Defines how LLD enforces MSVC SafeSEH defaults while allowing MinGW and explicit opt-out workflows.

## Risks
Accepting unsafe objects under SafeSEH weakens the security contract; rejecting disabled modes breaks legacy or MinGW inputs.

## Test/Build Signals
Expected error text names the incompatible object, and successful disabled-mode outputs show zero handler table/count.
