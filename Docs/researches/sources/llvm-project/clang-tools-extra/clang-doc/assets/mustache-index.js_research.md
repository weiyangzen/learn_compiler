# Research: sources/llvm-project/clang-tools-extra/clang-doc/assets/mustache-index.js

## Purpose
Adds interactive behavior for mustache-generated clang-doc HTML pages: resizable sidebar, syntax highlighting, and sidebar item hash navigation.

## Important APIs/Data Structures
The script uses DOM elements `#resizer`, `.sidebar`, `.sidebar-item-container`, and `pre code`. It relies on a global `hljs` object for highlight.js integration.

## Control Flow
On `DOMContentLoaded`, it wires mouse handlers for sidebar resizing, highlights each code block, removes the `hljs` class after highlighting, and attaches click handlers that copy child anchor `href` values into `window.location.hash`.

## Dependencies
Depends on generated mustache HTML structure, browser DOM events, and highlight.js being loaded by the page. It is added to default script assets by `support/Utils.cpp`.

## Integration Points
`getHtmlFiles` registers this asset as the default JS file for mustache HTML output. `tool/CMakeLists.txt` installs and copies it into the clang-doc share directory.

## Risks
The code assumes `#resizer`, `.sidebar`, anchors inside every sidebar item, and `hljs` all exist; missing elements will throw and stop subsequent behavior. Sidebar width bounds use viewport width only and may need CSS coordination for mobile. Click handling always uses the first anchor.

## Test/Build Signals
There is no compile step. Generated HTML smoke tests should confirm no console errors, sidebar dragging updates width within bounds, code highlighting runs, and sidebar hash links update as expected.
