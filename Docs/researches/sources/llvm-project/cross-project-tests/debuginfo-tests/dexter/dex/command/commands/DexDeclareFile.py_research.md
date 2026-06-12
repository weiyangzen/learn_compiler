# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/command/commands/DexDeclareFile.py

## Purpose
`DexDeclareFile` changes the source path associated with subsequent Dexter commands in the current physical file.

## Important APIs/Data Structures
The command accepts a single string `declared_file`, canonicalizes it with `PurePath`, stores it, and returns it from `eval()`. `get_name()` identifies the command to the parser.

## Control Flow
When `ParseCommand._find_all_commands_in_file` encounters this command, it resolves relative paths against `source_root_dir` or the current file directory, updates the active command path, and adds the declared file to the set of source files to include.

## Dependencies
It depends on `PurePath` and `CommandBase`.

## Integration Points
This command lets tests centralize Dexter annotations in one file while applying later commands to another source file. The parser returns declared files so the broader test run can include them in source-file handling.

## Risks
The command affects all following commands until another declaration changes the active path, so ordering is important. Relative paths depend on whether `source_root_dir` is set.

## Test/Build Signals
Parser output should include the declared path in the returned new-source-file set, and following commands should carry `command.path` equal to that declared path.
