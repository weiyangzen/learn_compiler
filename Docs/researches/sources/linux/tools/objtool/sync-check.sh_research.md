# Research: sources/linux/tools/objtool/sync-check.sh

## Purpose
Checks that selected tool-side copies of kernel ABI/source headers remain synchronized with their canonical kernel-tree versions.

## Important APIs/Data Structures
- `FILES` lists always-checked files, starting with `include/linux/objtool_types.h`.
- For `SRCARCH=x86`, additional objtool/x86 instruction, ORC, livepatch, and static-call files are checked.
- `SYNC_CHECK_FILES` lists x86 files with an ignore regex for marked lines.
- Shell functions `check_2()` and `check()` wrap `diff` invocation and warning output.

## Control Flow
The script requires `SRCARCH`, exits quietly if not run from the expected kernel/tools layout, changes to the kernel tree root, diffs each tool copy against the source copy, and prints warnings with suggested `diff -u` commands for mismatches.

## Dependencies
Requires POSIX shell, `diff`, expected relative directory layout, and `SRCARCH` in the environment.

## Integration Points
Used by objtool build or maintenance workflows to detect stale copied headers and generated instruction-decoder sources.

## Risks
The script warns but does not fail on mismatches. Relative path assumptions mean it silently exits outside the expected tree layout.

## Test/Build Signals
Missing `SRCARCH` is a hard error. Header drift appears as `Warning: Kernel ABI header ... differs...` lines. No output means either synchronized files or skipped layout.
