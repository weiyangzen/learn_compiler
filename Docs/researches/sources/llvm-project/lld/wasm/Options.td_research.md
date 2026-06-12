# Research: sources/llvm-project/lld/wasm/Options.td

## Purpose
`Options.td` is the TableGen source for wasm-ld command-line options. It defines option spellings, aliases, help text, value forms, and generated option IDs consumed by `Driver.cpp` through `Options.inc`.

## Important APIs/Data Structures
The file defines TableGen helper classes for flags, joined/separate arguments, boolean `--foo`/`--no-foo` pairs, and equals forms. It declares shared linker options such as `--gc-sections`, `--relocatable`, `--shared`, `--wrap`, `--undefined`, `-l`, `-L`, and `-Map`; wasm-specific options such as memory/table import/export, `--global-base`, `--initial-memory`, `--shared-memory`, `--export`, `--allow-undefined`, and feature controls; aliases for common GNU-compatible spellings; and LTO/ThinLTO options.

## Control Flow
TableGen generates `Options.inc`, including option IDs, string tables, prefixes, and metadata. `Driver.cpp` includes that generated file to construct the option enum, `OptTable::Info` array, and parser. Parsed options are then read into `ctx.arg` by `readConfigs()` or handled directly in driver control flow.

## Dependencies
This file includes `llvm/Option/OptParser.td` and depends on LLVM TableGen option classes. It has no C++ dependencies itself, but generated output must match the names used in `Driver.cpp`, such as `OPT_shared`, `OPT_thinlto_jobs`, and `OPT_export`.

## Integration Points
`Driver.cpp` is the primary consumer. Help text appears in `wasm-ld --help`. The build system must run TableGen to produce `Options.inc`; missing or renamed definitions break C++ compilation. Tests for command-line behavior indirectly validate these definitions.

## Risks
Misspelled or inconsistent option names break generated IDs or user compatibility. Help text and defaults can drift from driver behavior; for example defaults are often implemented in `readConfigs()` or `setConfigs()`, not here. Aliases must preserve GNU/lld compatibility while avoiding collisions, especially single-dash versus double-dash forms.

## Test/Build Signals
Build signals include successful TableGen generation and compilation of `Driver.cpp`. Runtime tests should cover option parsing forms, aliases, help output, invalid missing arguments, response-file parsing, LTO option forms, wasm memory/table options, and conflicting options diagnosed by the driver.
