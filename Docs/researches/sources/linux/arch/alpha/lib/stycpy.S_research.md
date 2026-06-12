# Research: sources/linux/arch/alpha/lib/stycpy.S

## Purpose
Acts as an Alpha assembly aggregation unit that selects and includes the appropriate string implementation fragments for this object file at compile time.

## Important APIs/Data Structures
- `strcpy.S`: included directly into this translation unit, so its symbols and control flow become part of the object built from `stycpy.S`.
- `ev67-strcat.S`: included directly into this translation unit, so its symbols and control flow become part of the object built from `stycpy.S`.
- `strcat.S`: included directly into this translation unit, so its symbols and control flow become part of the object built from `stycpy.S`.
- `ev6-stxcpy.S`: included directly into this translation unit, so its symbols and control flow become part of the object built from `stycpy.S`.
- `stxcpy.S`: included directly into this translation unit, so its symbols and control flow become part of the object built from `stycpy.S`.
- `CONFIG_ALPHA_EV67 and CONFIG_ALPHA_EV6`: compile-time selectors that choose EV67/EV6 versus generic Alpha string implementations.

## Control Flow
This file has no standalone runtime control flow. Its effective behavior is decided by the preprocessor: `#ifdef CONFIG_ALPHA_EV67` and `#ifdef CONFIG_ALPHA_EV6` choose which included implementation files contribute the actual code path for the resulting object.

## Dependencies
- Header dependencies: `strcpy.S`, `ev67-strcat.S`, `strcat.S`, `ev6-stxcpy.S`, and `stxcpy.S`.
- Local source inclusion: `strcpy.S`, `ev67-strcat.S`, `strcat.S`, `ev6-stxcpy.S`, and `stxcpy.S`.
- Configuration coupling: `CONFIG_ALPHA_EV67` and `CONFIG_ALPHA_EV6`.

## Integration Points
This file exists to build a composed Alpha object from shared implementation fragments. It is an integration point in the build graph rather than a leaf algorithm, and it lets configuration decide which CPU-tuned routines back the public string APIs.

## Risks
- The object composition depends on preprocessor include order and configuration guards; a wrong include or config combination can silently swap in the wrong CPU-tuned implementation.
- Because this file only aggregates other assembly files, debugging symbol ownership and duplicate-definition issues can be harder than with a normal single-purpose source file.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_ALPHA_EV67` and `CONFIG_ALPHA_EV6`.
- Source composition signal: the object text is assembled from `strcpy.S`, `ev67-strcat.S`, `strcat.S`, `ev6-stxcpy.S`, and `stxcpy.S`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
