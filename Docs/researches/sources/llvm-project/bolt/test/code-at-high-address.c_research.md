# Research: sources/llvm-project/bolt/test/code-at-high-address.c

## Purpose
This C lit test checks that BOLT can rewrite in place while pushing code to higher addresses when `--hot-functions-at-end` is active.

## Important APIs and Data Structures
The relevant functions are `foo`, `bar`, and `main`, with inline `FDATA` comments consumed by `link_fdata`. The important sections are `.bolt.org.text`, `.text.cold`, and `.text` as reported by `llvm-readelf`.

## Control Flow
The test builds a freestanding non-PIE executable with aligned functions, generates profile data from the comments, runs `llvm-bolt --use-old-text --hot-functions-at-end`, and checks both BOLT logs and section ordering/sizes.

## Dependencies
It depends on clang, `link_fdata.py`, `llvm-bolt`, `llvm-readelf`, FileCheck, and Linux ELF behavior.

## Integration Points
It integrates BOLT's profile-guided layout, old-text reuse, and section emission behavior.

## Risks
The test is sensitive to section layout choices, alignment, and whether the profile classifies `foo`/`main` as hot while `bar` remains cold. Linker section naming changes could affect checks.

## Test/Build Signals
Signals are a `BOLT-INFO`-style message about original `.text` reuse and readelf output proving `.bolt.org.text` has nonzero size before `.text.cold` and `.text`.
