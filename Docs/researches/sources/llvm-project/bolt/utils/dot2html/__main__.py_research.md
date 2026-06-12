# Research: sources/llvm-project/bolt/utils/dot2html/__main__.py

## Purpose
This module provides the package entry point for running the `dot2html` utility with `python -m`.

## Important APIs/data structures
It imports the sibling `dot2html` module and calls `dot2html.main()`.

## Control flow
When executed as `__main__`, it delegates directly to the implementation module.

## Dependencies
It depends on Python import resolution finding `dot2html.py` in the package context.

## Integration points
This file makes the utility usable as a module entry point in addition to invoking the script directly.

## Risks
The plain `import dot2html` can be sensitive to `sys.path` and package invocation context; a different module named `dot2html` could shadow it outside normal package execution.

## Test/build signals
Success is equivalent to `dot2html.main()` behavior: reading DOT input and writing HTML output.
