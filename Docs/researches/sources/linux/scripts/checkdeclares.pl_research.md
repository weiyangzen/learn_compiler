# Research: sources/linux/scripts/checkdeclares.pl

## Purpose

`checkdeclares.pl` scans header files for duplicate forward declarations of the same `struct`.

## Important APIs and Data Structures

- CLI accepts one or more header files.
- `%declaredstructs` counts declarations per file.
- `$dup_counter` tracks total duplicate findings.
- The declaration regex is `^\s*struct\s*(\w*);$`.

## Control Flow

The script validates arguments, then opens each file, counts lines that look like standalone `struct name;` declarations, and reports any struct declared more than once within the same file. If no duplicates are found across all files, it prints a clean summary.

## Dependencies

It depends on Perl and readable input files. It deliberately ignores preprocessing context, macros, and conditional compilation.

## Integration Points

Developers can run it manually over headers when cleaning duplicate declarations. It follows the style of `checkincludes.pl` but targets forward `struct` declarations.

## Risks

The regex can miss declarations with attributes, comments, or multiple declarations per line. It can report intentional duplicates under mutually exclusive preprocessor blocks because it does not model macros or `#ifdef`s.

## Test and Build Signals

Signals include duplicate warnings with file and struct name, or `No duplicate struct declares found.` when input headers are clean.
