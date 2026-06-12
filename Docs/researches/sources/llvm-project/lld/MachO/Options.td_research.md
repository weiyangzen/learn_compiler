# Research: sources/llvm-project/lld/MachO/Options.td

## Purpose
This TableGen file defines the command-line option surface for lld's Mach-O driver. It combines lld-specific `--` options with ld64-compatible `-` options, grouping them for help output and marking unsupported or compatibility-tracking options as hidden.

## Important APIs/Data Structures
The file imports `llvm/Option/OptParser.td` and defines options using TableGen records such as `Flag`, `Joined`, `Separate`, `JoinedOrSeparate`, `MultiArg`, `Alias`, `AliasArgs`, `MetaVarName`, `HelpText`, `Group`, and `Flags<[HelpHidden]>`. The `BB` multiclass creates paired boolean `--foo` / `--no-foo` options.

Option groups include `grp_lld`, `grp_kind`, `grp_libs`, `grp_content`, `grp_opts`, `grp_version`, `grp_dylib`, `grp_main`, `grp_bundle`, `grp_object`, `grp_resolve`, `grp_introspect`, `grp_symtab`, and `grp_rare`. The file covers output kind, architecture/output path, library/framework search and loading, synthetic content, optimization/layout, platform targeting, dylib metadata, executable settings, bundle/object modes, symbol resolution, diagnostics/introspection, symbol-table control, code signing, segment/section renaming, data const migration, and LTO/profile-guided options.

## Control Flow
This file is compiled by LLVM TableGen into option identifiers and parser tables. The Mach-O driver consumes those generated IDs to populate `config` and execute driver behavior. Aliases normalize spelling variants such as `-segcreate` to `-sectcreate`, version-min aliases, `-whyload`, and deprecated balanced-partitioning/profile options.

## Dependencies
The direct dependency is LLVM's option parser TableGen definitions. Runtime consumers are primarily `Driver.cpp`, `Config`, LTO setup, section-priority code, input loading, diagnostics, and output writer configuration.

## Integration Points
`SectionPriorities.cpp` consumes options related to `-order_file`, call graph sorting, IRPGO, and balanced partitioning. `OutputSegment.cpp` consumes segment/section rename, protection, and alignment config derived from options. `SyntheticSections.cpp` reflects options such as dead stripping, ICF/STABS retention, Objective-C stubs, chained fixups, deduplicated strings, tail merging, code signing, platform/output type, and undefined handling.

## Risks
This file is both a user interface contract and an implementation scoreboard. Hidden options may be parsed but not fully implemented, so removing `HelpHidden` without driver support can expose broken behavior. Alias definitions must match expected argument shapes; a wrong `Joined` vs `Separate` kind changes parsing. ld64 compatibility is sensitive to spelling, default behavior, and whether an option is accepted silently, warned, or rejected.

## Test/Build Signals
Build signals come from TableGen generation and driver compilation against generated option IDs. Tests should cover `--help` / `--help-hidden`, alias parsing, hidden-option acceptance, invalid argument forms, lld-specific options, ld64 compatibility spellings, and config effects for options such as `--icf=`, `--deduplicate-strings`, `-platform_version`, `-undefined`, `-rename_section`, and `-rename_segment`.
