# Research: sources/linux/scripts/spdxcheck.py

## Purpose
`spdxcheck.py` validates SPDX license identifiers in kernel files against the authoritative `LICENSES` tree and reports missing or invalid identifiers.

## Important APIs/Data Structures
Classes include `ParserException`, `SPDXException`, `SPDXdata`, `dirinfo`, `id_parser`, and `pattern`. `read_spdxdata()` loads valid licenses and exceptions from Git tree content. `id_parser` contains PLY lexer/parser rules for `ID`, `WITH`, `AND`, `OR`, and parentheses. Directory accounting is tracked in `spdx_dirs`.

## Control Flow
The CLI parses paths, directory reporting, exclude files, max scan lines, and verbosity. It opens the current Git repo, loads SPDX license metadata, builds the parser, loads exclude rules, scans stdin, files, subtrees, or the whole tree, parses the first SPDX line within `maxlines`, updates statistics, and emits optional verbose, directory, and file reports.

## Dependencies
It depends on Python 3, PLY `lex`/`yacc`, GitPython, locale decoding, fnmatch, and a Git checkout containing `LICENSES` and `scripts/spdxexclude`.

## Integration Points
Kernel licensing checks and developer scripts use it to enforce SPDX headers. `spdxcheck-test.sh` is the local smoke-test entry point.

## Risks
It scans only the configured first lines, so late identifiers are treated as missing. It reads license metadata from Git objects but opens file paths from the worktree, so unusual checkout states can matter. Parser validity depends on SPDX metadata being internally consistent.

## Test/Build Signals
Invalid expressions are printed with file, line, column, and token. Verbose output reports license counts, checked files, missing files, and errors. Exit status is zero for completed scans even when files are missing SPDX unless an exception occurs.
