# Research: sources/gcc/libsanitizer/merge.sh

## Purpose
This maintenance script pulls a fresh snapshot of upstream LLVM `compiler-rt` and copies the relevant libsanitizer subtrees into the GCC vendored tree. It automates most of the repetitive import workflow and updates the recorded merge revision.

## Important APIs/data structures
- `get_upstream`, `get_current_rev`, `list_files`, `change_comment_headers`, `merge`, and `fatal` are the key shell functions.
- `merge()` compares a local subtree with `upstream/compiler-rt/...` and copies, adds, or removes files accordingly.
- The script rewrites the `MERGE` file with the upstream git revision.

## Control flow
The script validates that it is run from a directory ending in `libsanitizer`, clones `llvm-project` into `upstream/`, computes the revision, merges each listed subtree (`include/sanitizer`, `asan`, `lsan`, `tsan`, `sanitizer_common`, `interception`, `ubsan`, `hwasan`), copies `builtins/assembly.h`, deletes `upstream/`, and overwrites the `MERGE` metadata file.

## Dependencies
It depends on `bash`, `git`, `sed`, `awk`, `cp`, `ls`, `sort`, and `uniq`. Its file matching logic only considers `*.cc`, `*.cpp`, `*.h`, `*.inc`, and `*.S` names.

## Integration points
This is not part of the runtime; it is part of the vendor-update workflow. The LSan and sanitizer-common files in this work item are exactly the kind of inputs the script copies during an upstream merge.

## Risks
The script is destructive: it removes and recreates `upstream/`, overwrites local files, and runs `git rm` for files missing upstream. Its file enumeration is shallow, its comment-header rewrite is heuristic, and it assumes network access plus a clean enough working tree to stage additions/removals sensibly.

## Test/build signals
There are no unit tests here; the primary signals are successful upstream clone, a sensible `MERGE` revision, and a regenerated source tree that still builds. Because the script touches `lsan` and `sanitizer_common` subtrees directly, build validation after running it is essential.
