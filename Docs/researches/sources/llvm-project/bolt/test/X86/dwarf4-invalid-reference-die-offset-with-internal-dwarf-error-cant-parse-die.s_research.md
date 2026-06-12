# Research: sources/llvm-project/bolt/test/X86/dwarf4-invalid-reference-die-offset-with-internal-dwarf-error-cant-parse-die.s

## Purpose
This companion invalid-reference test ensures BOLT reports an internal DWARF parse warning, not an out-of-section warning, when a reference points within `.debug_info` but cannot be parsed as a valid DIE.

## Important APIs/Data Structures
The program defines `_Z4loadv`, `_Z5storeii`, `main`, and static pair storage. The debug variable DIE has a manually modified `DW_AT_type [DW_FORM_ref4]` pointing to offset `0x8c`.

## Control Flow
`load` and `store` operate on the two pair fields; `main` returns zero. The runtime path is secondary to malformed debug metadata.

## Dependencies
It requires system Linux, `llvm-mc -dwarf-version=4`, `%clang -dwarf-4`, `llvm-bolt --update-debug-sections -v 1`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points
It tests BOLT's DWARF DIE parser and diagnostic classification for in-section references that land at non-DIE or unparsable data.

## Risks
An in-section invalid offset can trigger assertions if the parser assumes all referenced offsets start valid DIEs. Misclassification can hide true internal parsing errors.

## Test/Build Signals
BOLT must print `BOLT-WARNING: [internal-dwarf-error]: could not parse referenced DIE at offset:` and must not print `Referenced DIE offsets not in .debug_info`; dwarfdump confirms the `0x0000008c` reference.

