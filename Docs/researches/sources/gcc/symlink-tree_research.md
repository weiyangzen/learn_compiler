# Research: sources/gcc/symlink-tree

**Purpose**

- Recursively mirrors a source directory into the current directory as a tree of symlinks, skipping selected names.
- Used to construct shadow trees without copying file contents.

**Important APIs/data structures**

- Positional interface: `symlink-tree srcdir "ignore1 ignore2 ..."`.
- Built-in ignore additions: `. .. CVS`.
- Recursion uses the script itself via adjusted `prog` and `newsrcdir` paths.

**Control flow**

- Validates that at least a source directory was provided.
- Normalizes its own path and the source path so recursive calls work from subdirectories.
- Iterates over `ls -a` of the source tree; directories are recursed into unless ignored, regular files are re-linked with `ln -s` after removing any existing target.

**Dependencies**

- Requires shell, `ls`, `mkdir`, `rm`, and `ln -s`.
- Assumes a filesystem that supports symbolic links.

**Integration points**

- Useful in build setups that want a writable build tree referencing immutable or shared source files.
- Historically relevant for GCC/configure-generated build layouts on some hosts.

**Risks**

- Uses `ls` and word splitting, so paths containing whitespace or shell-special characters are unsafe.
- Unconditionally removes existing files before linking.
- Recursive behavior depends on the simple ignore list and can traverse more than intended if the source tree layout changes.

**Test/build signals**

- Prints whether each path is being linked or recursed into.
- Correctness is visible as a parallel symlinked directory tree rooted at the current working directory.
