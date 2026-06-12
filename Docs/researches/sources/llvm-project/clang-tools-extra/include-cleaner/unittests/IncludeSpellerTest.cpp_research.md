# Research: sources/llvm-project/clang-tools-extra/include-cleaner/unittests/IncludeSpellerTest.cpp

## Purpose
This file tests conversion from a resolved include-cleaner `Header` to a textual include spelling. It validates default spelling behavior, relative include search paths, and custom spelling strategy registration.

## Important APIs/data structures
The key API is `spellHeader(IncludeSpeller::Input)`, where input contains a `Header`, `HeaderSearch`, and main-file entry. `DummyIncludeSpeller` subclasses `IncludeSpeller` and is registered with `IncludeSpellingStrategy::Add<DummyIncludeSpeller>`.

## Control flow
`testRoot()` and `testPath()` build stable platform-specific absolute paths. Tests construct `TestAST` instances with in-memory files and compiler include arguments, then call `spellHeader()` for physical and standard-library headers. The custom speller returns `<bits/stdc++.h>` for standard headers and quoted paths relative to the test root for physical headers.

## Dependencies
The file uses include-cleaner `IncludeSpeller`, `Analysis`, and `Types`; Clang `Preprocessor`/`HeaderSearch`; `TestAST`; LLVM path utilities; and standard-library header mapping.

## Integration points
It checks include-cleaner's integration with Clang header search and its pluggable include spelling strategy registry. It also verifies that relative `-I` paths are resolved against `TestInputs::WorkingDir`.

## Risks
Path behavior is platform-sensitive, so the helpers explicitly normalize native separators and root paths. The dummy global registration can affect strategy selection in this test binary if strategy names collide or registry behavior changes.

## Test/build signals
Passing tests show that physical headers under the test root spell as quoted relative paths, system search paths spell as angled includes, standard headers can be overridden by a registered strategy, and relative include directories work from a non-default working directory.
