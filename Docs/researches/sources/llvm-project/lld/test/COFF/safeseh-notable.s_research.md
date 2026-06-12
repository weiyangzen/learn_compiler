# Research: sources/llvm-project/lld/test/COFF/safeseh-notable.s

## Purpose
Checks the secure default when SafeSEH is requested but no `_load_config_used` table is present.

## Important APIs/Data Structures
`llvm-mc`, `lld-link -safeseh`, `llvm-readobj --file-headers`, `IMAGE_DLL_CHARACTERISTICS_NO_SEH`, and load-config data directory fields.

## Control Flow
The object includes an exception handler but no load-config global. Linking with SafeSEH succeeds and the output headers are inspected.

## Dependencies
Depends on i686 SEH metadata, load-config discovery, and PE optional-header characteristic emission.

## Integration Points
Covers the policy choice that absent SafeSEH-compatible load config means the output declares no SEH handlers.

## Risks
Failing to set `NO_SEH` could make an image appear to support unmanaged exception handlers without a valid SafeSEH table.

## Test/Build Signals
FileCheck expects `IMAGE_DLL_CHARACTERISTICS_NO_SEH`, zero load-config directory RVA/size, and no load-config dump.
