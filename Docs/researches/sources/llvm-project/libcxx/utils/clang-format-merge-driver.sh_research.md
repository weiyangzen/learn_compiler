# Research: sources/llvm-project/libcxx/utils/clang-format-merge-driver.sh

## Purpose
Git merge driver that formats merge stages before merging across libc++ tree-wide clang-format changes.

## Important APIs/Data Structures
Inputs base/current/other/path, clang-format invocations, git merge-file.

## Control Flow
The script rewrites the base, current, and other temporary files through clang-format --style=file with the repository path as assumed filename, then delegates to git merge-file with labels.

## Dependencies
Depends on clang-format, git merge-file, and Git merge driver configuration.

## Integration Points
Installed manually in .git/config for contributors rebasing old patches across mechanical formatting commits.

## Risks
It mutates merge temporary files and assumes clang-format is the desired normalization. Wrong style file or tool version can alter conflict shape.

## Test/Build Signals
Signal is git merge-file exit status and reduced formatting-only conflicts during rebases.
