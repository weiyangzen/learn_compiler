# Research: sources/gcc/libgo/godeps.sh

## Purpose
This script generates make-style dependency lines for Go package compilation units. It extracts imports from one or more Go source files and emits the transitive `.gox` prerequisites that libgo’s makefiles include.

## Important APIs/Data Structures
The external interface is `godeps.sh OUTPUT INPUTS...`. Internally it is a text-processing pipeline over the input files using `sed`, `grep`, and `sort -u` to derive import paths, filtering out `unsafe` and malformed `%` lines before appending `.gox`.

## Control Flow
After validating that at least one argument exists, the script shifts off the output name, concatenates the remaining Go files, extracts both single-line and parenthesized import declarations, normalizes them to package paths, deduplicates them, and finally prints a single dependency rule of the form `output: files deps`.

## Dependencies
It depends on standard shell utilities and on Go source using import syntax simple enough for the text filters to understand. It does not parse Go syntax fully, so it relies on the constrained form of source files seen in the libgo tree.

## Integration Points
The generated rule is intended to be included by the libgo makefiles so that changes in imported package archives rebuild dependent package objects. The `.gox` suffix shows that it is tailored to gccgo/libgo package artifact naming rather than the standard Go toolchain.

## Risks
Because this is regex-based rather than AST-based, unusual formatting, comments, raw-string edge cases, or future syntax changes could confuse the import extractor. It also sees only direct imports in the listed files and assumes import paths map directly to `.gox` outputs.

## Test/Build Signals
The practical signal is generated output or a successful build step that consumes this script without mismatches.
