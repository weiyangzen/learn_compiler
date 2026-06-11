# Research: sources/libabigail/tools/binilint.cc

Source group: `group-004749-e8c7b494f41c`
Grouped report: `Docs/researches/groups/group-004749-e8c7b494f41c_research.md`

## `sources/libabigail/tools/binilint.cc`
- Purpose: minimal INI parser smoke-test tool. It reads an INI config from a file or stdin and writes the parsed config back out unless `--noout` is set.
- Important symbols/config: `options` only covers help, stdin mode, output suppression, and a single path. Main work is `read_config(...)` plus `write_config(...)`.
- Dependencies: entirely built on `abg-ini.h` facilities (`config`, `read_config`, `write_config`) with no ABI/corpus logic.
- Integration role: test/support utility for libabigail’s INI subsystem, probably used to validate suppression/config parsing infrastructure indirectly.
- Risks: `wrong_command_line_usage` is set for extra positional arguments but never checked, so bad positional usage can be accepted silently. If both a path and `--from-stdin` are given, stdin wins without a diagnostic.
- Study notes: unlike the ABI tools, this one is intentionally thin: there is no file existence check, no version output, and failure is represented solely by `!conf` as the process exit code.
