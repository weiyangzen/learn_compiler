# Research: sources/llvm-project/lld/test/ELF/debug-names-different-aug-string.s

## Purpose
Tests lld behavior when input `.debug_names` uses an augmentation string different from lld's normal `LLVM0700` value.
This checks compatibility behavior rather than malformed input: the section is structurally usable, but its producer augmentation is intentionally changed to `LLVM9999`.

## Important APIs/Data Structures
Uses `.debug_names` header augmentation data and lld `--debug-names` output generation/merging.
The test combines a modified `Inputs/debug-names-a.s` with `Inputs/debug-names-b.s`, so lld has to decide how to handle a nonstandard augmentation while building one output name index.

## Control Flow
The object is assembled, linked with debug-name generation enabled, and inspected with `llvm-dwarfdump` or diagnostics as specified by FileCheck.
The `sed` command rewrites the augmentation string before assembly. `llvm-dwarfdump -debug-names` then verifies that the final output uses an empty augmentation string rather than blindly preserving the incompatible value.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points
Covers compatibility checks for DWARF v5 name-index augmentation strings.
It sits at the boundary between input accelerator-table parsing and output accelerator-table synthesis.

## Risks
Treating incompatible augmentation strings as identical can misparse entry attributes; rejecting too much can lose usable debug names.
The intended behavior is a conservative fallback that still emits a readable index.

## Test/Build Signals
The checked output confirms lld's expected warning/fallback or generated index behavior for the different augmentation string.
The concrete checked signal is a `.debug_names` header with DWARF32, version 5, and `Augmentation: ''`.
