# Research: sources/llvm-project/lld/ELF/Options.td

## Purpose

This TableGen file defines the ELF lld command-line option surface consumed by LLVM's option parser. It provides canonical options, aliases, help text, metavariables, value hints, hidden testing flags, compatibility-only ignored options, and LTO plugin compatibility spellings. The file is declarative rather than executable C++, but it controls which command-line tokens the ELF driver can recognize and how equivalent spellings are normalized.

## Important APIs/Data Structures

The file builds on `llvm/Option/OptParser.td` classes. Local convenience abstractions reduce repeated option spelling patterns:

- `FF` and `JJ` define long `--`-only flag and joined options.
- `F` and `J` accept both `--` and `-` for multi-letter options where compatibility requires it.
- `EEq` and `Eq` define separated and joined-with-equals forms, with the `*_eq` spelling aliased back to the separated option.
- `BB` and `B` define positive/negative boolean option pairs such as `--relax` and `--no-relax`.

Each `def` or `defm` creates an option ID used by generated option tables. `Alias` and `AliasArgs` normalize legacy, short, or plugin spellings to the main option.

## Control Flow

There is no runtime control flow in this file. The effective flow is generation-time: TableGen reads these definitions, emits option metadata, and the ELF driver later receives parsed arguments using the generated IDs. Definitions are grouped by feature area: core ELF link behavior, linker script and layout options, diagnostics, symbol handling, relocation/output controls, LTO, plugin compatibility, ignored compatibility options, and hidden testing/target flags.

## Dependencies

The only explicit source dependency is `llvm/Option/OptParser.td`. The options named here are dependencies for C++ argument parsing code outside this file; within the listed subset, visible integration includes script-oriented options such as `script`, `default_script`, `version_script`, `dynamic_list`, `defsym`, `section_start`, `Map`, memory/output format flags, relocation flags such as `emit_relocs`, `pack_dyn_relocs`, `check_dynamic_relocations`, compression flags, and target relaxation switches used by output section and relocation behavior.

## Integration Points

The parser generated from this file feeds `ctx.arg` fields referenced by the listed C++ files. Examples in this subset include `OutputSections.cpp` using compression, binary output, architecture, relocatable, and dynamic relocation check options; `Relocations.cpp` using PIC/shared/no-copy-reloc/text-relocation/TLS/ifunc/thunk-related options; and `ScriptParser.cpp` honoring script syntax that mirrors command-line options like `ENTRY`, `OUTPUT_FORMAT`, `TARGET`, and `SEARCH_DIR`.

## Risks

Option aliasing is compatibility-sensitive. A wrong `Alias`, missing joined/separate form, or one-dash/two-dash spelling choice can silently change driver behavior. Boolean multiclasses must keep positive and negative defaults aligned with the consuming C++ defaults. Hidden options still affect tests and internal behavior, so treating them as unused can break validation. Compatibility ignored options are also part of user-facing behavior because compiler drivers may pass them unconditionally.

## Test/Build Signals

Build signal comes from TableGen option generation: malformed class use, aliases, or option values should fail generation/compilation. Behavioral tests should exercise representative spellings: short aliases (`-T`, `-M`, `-r`), joined versus separated forms, boolean negations, LTO `plugin-opt` aliases, hidden options, and ignored compatibility options. Since this file does not execute directly, meaningful failures appear as option parsing errors or changed downstream `ctx.arg` behavior.
