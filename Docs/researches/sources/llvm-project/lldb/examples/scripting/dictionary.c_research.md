# Research: sources/llvm-project/lldb/examples/scripting/dictionary.c

## Purpose

`dictionary.c` is a small C program used by LLDB scripting examples. It loads words from a file into a binary search tree and then interactively answers whether stdin words exist in that tree.

## Important APIs and Data Structures

- `tree_node` stores a `const char *word` plus `left` and `right` child pointers.
- `strip(char **word)` trims non-alphabetic characters from the beginning and end of a token in place.
- `insert(tree_node *root, char *word)` inserts a unique word into the binary search tree.
- `populate_dictionary(tree_node **dictionary, char *filename)` reads tokens from a file and initializes/populates the tree.
- `find_word(tree_node *dictionary, char *word)` recursively searches the tree.
- `print_tree(tree_node *dictionary)` emits an in-order sorted listing.
- `main()` loads the dictionary and loops over interactive search input.

## Control Flow

`main` requires a filename argument, calls `populate_dictionary`, then lowercases each search line and strips its trailing newline before calling `find_word`. Population reads whitespace-delimited tokens, duplicates and strips them, creates the root on the first word, and recursively inserts later words by `strcmp` ordering. Searches follow the same ordering until they find a match or a null child.

## Dependencies

The program depends on the C standard library headers `ctype.h`, `stdio.h`, `stdlib.h`, and `string.h`. It uses `fopen`, `fscanf`, `malloc`, `strdup`, `strcmp`, `strlen`, `tolower`, `fgets`, and stdio streams.

## Integration Points

The companion `tree_utils.py` assumes exactly this `tree_node` layout and child order when traversing the program under LLDB. The example is meant to produce live debuggee data that LLDB Python scripts can inspect through `SBValue`.

## Risks

`filename` is uninitialized when `argc != 2`, so the `if (!filename)` check has undefined behavior. `strip()` can return `NULL`, but `populate_dictionary()` can still dereference or store the resulting value. Allocated nodes and strings are never freed. The tree is unbalanced, so sorted input can cause deep recursion and slow search. Input words loaded from the file are not lowercased, while query words are.

## Test/Build Signals

Signals include compiling the file as C, running it with a word file, seeing `Dictionary loaded.`, and getting `Yes!`/`No!` answers for known words. LLDB-specific validation includes stopping after population and using `tree_utils.py` to compute paths, sizes, and sorted traversal from the `dictionary` variable.
