# Research: sources/llvm-project/lldb/examples/scripting/tree_utils.py

## Purpose

`tree_utils.py` provides LLDB Python helper functions for inspecting the binary search tree produced by `dictionary.c`. It demonstrates recursive traversal of debuggee data through LLDB `SBValue` objects.

## Important APIs and Data Structures

- `DFS(root, word, cur_path)` searches for `word` and returns a path string of `L`/`R` steps from the root.
- `tree_size(root)` recursively counts tree nodes.
- `print_tree(root)` prints node words in sorted order.
- The expected data layout is `tree_node { word, left, right }` from `dictionary.c`.

## Control Flow

`DFS` extracts `word`, `left`, and `right` fields by name, normalizes the string summary by stripping quotes, compares the target word with the node word, and recurses left or right while appending path letters. `tree_size` treats null pointer values as empty subtrees and recurses by child index. `print_tree` performs in-order traversal using child indices `1` and `2` for left and right.

## Dependencies

The file assumes the LLDB Python module is already imported by the interactive session. It uses `SBValue.GetChildMemberWithName`, `GetChildAtIndex`, `GetSummary`, and `GetValue`, plus integer conversion of pointer values from hex strings.

## Integration Points

These helpers are loaded into an LLDB session debugging `dictionary.c`. They can be called from the LLDB Python prompt or command expressions to inspect the live `dictionary` root pointer.

## Risks

The functions are tightly coupled to `dictionary.c` field names and order. `tree_size` tests `root.GetValue` instead of calling it in the first null check, so only the later conversion actually detects nulls. `DFS` assumes summaries are non-empty quoted strings; invalid pointers or optimized-out fields can raise Python exceptions. Recursion depth follows tree height.

## Test/Build Signals

Signals include importing the helpers in LLDB, passing the `dictionary` variable as `root`, matching `tree_size()` to the number of unique loaded words, `DFS()` returning expected paths, and `print_tree()` producing sorted word summaries.
