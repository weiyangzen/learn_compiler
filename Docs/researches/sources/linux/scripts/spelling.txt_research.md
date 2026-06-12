# Research: sources/linux/scripts/spelling.txt

## Purpose
`spelling.txt` is a curated dictionary of common misspellings and preferred corrections used by kernel spelling checks.

## Important APIs/Data Structures
Each non-comment line uses the data format `mistake||correction`. Comment lines at the top document provenance, GPLv2 licensing, and the line format. Entries may correct single words or short phrases.

## Control Flow
The file has no executable control flow. Consumers read it line by line, ignore comments, split on `||`, and use the left side as the bad spelling pattern and the right side as the suggested replacement.

## Dependencies
It depends on external checker scripts that understand the `||` delimiter contract. The list is sorted broadly alphabetically by misspelling.

## Integration Points
Kernel linting and spelling-maintenance tools use this file to flag typo patterns in source, comments, and documentation.

## Risks
Overbroad entries can create false positives, especially for identifiers, abbreviations, names, or domain-specific terms. Corrections must preserve intended English variant and technical meaning.

## Test/Build Signals
There is no standalone build signal. Checker output should show suggested replacements from this mapping; list changes are validated by running the relevant spelling checker over representative files.
