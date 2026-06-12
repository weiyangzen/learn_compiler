# Research: sources/llvm-project/bolt/utils/dot2html/dot2html.py

## Purpose
This Python utility embeds a DOT graph into an HTML template for browser-based graph visualization.

## Important APIs/data structures
It defines `BASE_PATH`, `HTML_TEMPLATE_NAME`, `HTML_TEMPLATE_PATH`, and `main()`. It uses `argparse.FileType` for optional input and output files.

## Control flow
`main` parses optional DOT input and HTML output paths, opens `d3-graphviz-template.html`, streams template lines, and replaces the line containing `<INSERT_DOT>` with the full DOT input.

## Dependencies
It depends on Python standard modules `argparse`, `os`, `sys`, and a template file adjacent to the script.

## Integration points
The utility supports BOLT graph/debug output workflows that produce DOT and need shareable HTML rendering.

## Risks
The template file is opened without a context manager and must exist next to the script. DOT content is inserted verbatim, so escaping is delegated to the template's expectations.

## Test/build signals
A successful run writes an HTML document containing the input DOT where the template marker was found.
