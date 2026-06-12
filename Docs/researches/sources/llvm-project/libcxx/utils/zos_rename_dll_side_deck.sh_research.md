# Research: sources/llvm-project/libcxx/utils/zos_rename_dll_side_deck.sh

## Purpose
Renames the DLL name embedded in a z/OS side deck file after libc++abi shared-library linking.

## Important APIs/Data Structures
The Bash script accepts `<side deck file> <old dll name> <new dll name>`. Functions are `error`, `usage`, `rename_dll_name_inside_side_deck`, and `main`.

## Control Flow
The script validates all three arguments and side-deck existence, checks that the new name is not longer than the old name, computes leading padding if needed, creates a tagged temporary file with `chtag -tc1047`, uses `sed` to rewrite `IMPORT` lines, and replaces the original file.

## Dependencies
Depends on Bash, `sed`, `mv`, `touch`, and z/OS `chtag`. It assumes side decks use EBCDIC code page 1047 handling.

## Integration Points
Invoked by libcxxabi `src/CMakeLists.txt` as a z/OS post-build command for `cxxabi_shared`.

## Risks
Names containing sed metacharacters or quotes are not escaped. Replacement requires the new DLL name to fit in the old field. Error text has a minor grammar issue but is functional.

## Test/Build Signals
Successful build leaves a rewritten side deck. Missing arguments, missing file, or an overlong name exits non-zero with `ERROR:`.
