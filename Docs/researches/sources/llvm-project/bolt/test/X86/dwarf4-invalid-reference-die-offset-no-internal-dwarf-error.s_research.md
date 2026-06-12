# Research: sources/llvm-project/bolt/test/X86/dwarf4-invalid-reference-die-offset-no-internal-dwarf-error.s

## Purpose
This test ensures BOLT does not assert when a DWARF DIE reference points outside `.debug_info`, and that it reports the external invalid offset clearly.

## Important APIs/Data Structures
The code defines `_Z4loadv`, `_Z5storeii`, `main`, and static pair storage split as `_ZL1p.0` and `_ZL1p.1`. The debug variable DIE has a manually modified `DW_AT_type [DW_FORM_ref4]` pointing to offset `0x91`.

## Control Flow
`load` reads both pair fields and adds them; `store` writes both fields; `main` returns zero. The control flow is simple so the invalid-reference handling is isolated.

## Dependencies
It depends on system Linux, `llvm-mc -dwarf-version=4`, `%clang -dwarf-4`, `llvm-bolt --update-debug-sections -v 1`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points
It targets BOLT's DWARF reference validation when updating debug sections.

## Risks
Invalid ref offsets can crash recursive DIE parsing or produce misleading internal-error diagnostics when the offset is simply outside `.debug_info`.

## Test/Build Signals
BOLT output must contain `Referenced DIE offsets not in .debug_info` followed by `91`, while dwarfdump confirms the input variable has `DW_AT_type ... 0x00000091`.

